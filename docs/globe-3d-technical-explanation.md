# Globe 3D 效果技术解释

这份说明是写给喜欢 vibe coding 的朋友看的：不追求一上来就啃完整代码，而是先把这个 3D Globe 的实现思路、数据流和交互逻辑讲清楚。

## 核心思路

这个 Globe 不是一张假 3D 地图图片，而是一个浏览器里的 Three.js/WebGL 场景。项目没有从零手写 WebGL，而是用 `react-globe.gl` 做底层 3D 地球渲染，再把我们的捐赠数据转成它能理解的几类图层：

- 地球球体和地图瓦片
- 国家 GeoJSON 多边形
- 国家/洲名 HTML 标签
- 捐赠流向 arcs
- hover/click/pin/search 的 React 状态

入口在 `src/features/dashboard/flowlens-dashboard.tsx`。这里用动态加载：

```ts
const Globe = dynamic(() => import("react-globe.gl"), { ssr: false });
```

这样做是因为 WebGL 只能在浏览器端跑，不能让 Next.js SSR 时去渲染。

## 数据怎么变成弧线

后端不会把每一条 donation 原始记录都丢给前端，而是先按 `donor_country -> recipient_country` 聚合成 corridor。

核心逻辑在 `src/server/analytics/cleaned-repository.ts` 的 `getGlobeFlows()`。

SQL 大致做了这些事：

```sql
GROUP BY donor_country, recipient_country
SUM(total_funding)
SUM(unique_projects)
ARRAY_AGG(DISTINCT year_label)
ARRAY_AGG(DISTINCT flow_type)
```

也就是说，一条 3D 弧线不是一条原始 donation，而是一组被聚合后的国家到国家资金走廊。

接着后端用 `geo_lookup` 把国家名映射成：

- ISO2 / ISO3
- display name
- latitude / longitude

这部分在 `src/server/analytics/country-metadata.ts`。最后返回给前端的 `GlobeFlow` 里面就有 donor 和 recipient 的经纬度。

前端通过这个请求拿 Globe 数据：

```ts
/api/v1/dashboard-data?view=globe_flows
```

调用封装在 `src/features/dashboard/api.ts` 的 `getGlobeFlows()`。

## 国家聚焦逻辑

前端拿到 rows 后，不是直接渲染全部，而是先归一化：

```ts
normalizeCorridors(rows)
```

这个函数会丢掉没有 ISO3 或没有经纬度的数据，并生成这样的 corridor id：

```ts
USA->KEN
```

位置在 `src/features/dashboard/globe-country-focus.ts`。

然后 `buildCountryCorridorIndex()` 会建一个国家索引：

```ts
{
  USA: {
    inbound: [...],
    outbound: [...],
    selfFlows: [...],
    totalInboundUsd,
    totalOutboundUsd,
    netUsd,
    connectedCountryCount
  }
}
```

所以 hover 或 click 某个国家时，不需要重新请求 API，只要从这个内存索引里拿它相关的 inbound/outbound corridors。这个设计很适合交互式 3D，因为鼠标移动不能每次都打后端。

## 三种交互状态

Globe 的状态模型很简单：

```ts
const mode = pinnedCountryIso3
  ? "pinned-focus"
  : hoveredCountryName
    ? "hover-focus"
    : "overview";

const activeCountryIso3 = pinnedCountryIso3 ?? hoveredCountryIso3 ?? null;
```

所以实际有三种模式：

- `overview`: 默认视图，只显示 Top corridors
- `hover-focus`: 鼠标悬停国家，临时显示这个国家的流入/流出
- `pinned-focus`: 点击国家后固定视角，打开右侧 panel

可见的 corridors 由这里决定：

```ts
if (activeCountryIso3) return focusedResult.visible;
return overviewCorridors.map(...);
```

这就是为什么默认状态不会是一团乱线，而点击某个国家后又能瞬间只看到它相关的流向。

## 3D 弧线是怎么画出来的

真正传给 Globe 的数据叫 `arcs`。每条 arc 有这些字段：

```ts
{
  startLat,
  startLng,
  endLat,
  endLng,
  color,
  opacity,
  width,
  dashLength,
  dashGap,
  dashAnimateTime
}
```

然后在 `<Globe />` 里绑定给 `react-globe.gl`：

```tsx
<Globe
  arcsData={arcs}
  arcStartLat={(d) => d.startLat}
  arcStartLng={(d) => d.startLng}
  arcEndLat={(d) => d.endLat}
  arcEndLng={(d) => d.endLng}
  arcColor={(d) => [...]}
  arcAltitudeAutoScale={0.34}
  arcStroke={(d) => d.width}
  arcDashLength={(d) => d.dashLength}
  arcDashGap={(d) => d.dashGap}
  arcDashAnimateTime={(d) => d.dashAnimateTime}
/>
```

这里的关键 vibe 是：我们只给起点/终点经纬度，`react-globe.gl` 会自动把它们投射到球面上，并生成贴着地球拱起来的 3D 弧线。

几个视觉参数的作用：

- `arcAltitudeAutoScale={0.34}` 控制弧线离地球表面的高度
- `arcDashLength` 控制虚线段长度
- `arcDashGap` 控制虚线间隔
- `arcDashAnimateTime` 控制 dash 沿着线移动，看起来像资金在流动
- `arcColor` 用透明度和渐变表达强弱
- `arcStroke` 控制线宽

这版视觉编码是：

- outbound: 暖色 `#f59e0b`
- inbound: 冷色 `#38bdf8`
- overview: 根据底图使用蓝色系
- 金额越大，透明度越高
- 当前线宽固定为 `1.15`，所以金额主要不是靠粗细，而是靠 opacity 和排序体现

## 国家本身怎么 hover 和 click

国家边界来自：

```txt
public/geo/ne_110m_admin_0_countries.geojson
```

前端加载后传给 Globe：

```tsx
<Globe
  polygonsData={countryPolygons}
  polygonCapColor={...}
  polygonStrokeColor={...}
  onPolygonHover={...}
  onPolygonClick={...}
/>
```

hover 时国家颜色变亮，点击时设置 `pinnedCountryIso3`。

国家高亮主要靠：

- `polygonAltitude`: 让 hover/pinned 国家稍微凸起来
- `polygonCapColor`: 改变国家填充色
- `polygonStrokeColor`: 改变国家边界线颜色

点击国家时还会调用：

```ts
globe.pointOfView({ lat, lng, altitude }, 900);
```

也就是让相机在 900ms 内平滑转到对应国家。

一旦国家被 pinned，自动旋转会关掉：

```ts
controls.autoRotate = !pinnedCountryIso3;
```

这样用户可以稳定查看一个国家的 inbound/outbound corridors。

## 标签是怎么处理的

Globe 上的洲名和国家名不是贴图，而是 HTML elements：

```tsx
htmlElementsData={globeTextLabels}
htmlLat={(label) => label.lat}
htmlLng={(label) => label.lng}
htmlAltitude={(label) => ...}
htmlElement={htmlLabelElement}
```

代码会根据相机高度决定显示洲名还是国家名：

- 缩远时显示洲名
- 拉近时显示国家名
- pinned 国家时只强调当前国家，避免画面太吵

为了避免标签糊成一片，代码还做了简单的可见性和碰撞控制：优先显示更大、更靠近当前视角中心的国家标签。

## 为什么看起来像完整产品

它不只是 3D 球好看，关键是“数据状态”和“视觉状态”是绑在一起的：

- 后端聚合保证不会渲染几千条乱线
- overview 只显示 Top N，避免线条毛线团
- hover/click 用国家索引即时切换 arcs
- pinned panel 展示 inbound/outbound/net/connected countries
- 搜索国家也走同一套 pin 逻辑
- WebGL 不可用时有 2D fallback

所以这个 Globe 的效果，本质上是：

> 用 `react-globe.gl` 负责 3D 地球和弧线，用 React 状态机控制用户关注哪个国家，用后端聚合 corridor 数据保证画面干净，再用颜色、透明度、dash 动画表达资金流向。

