# MapLibre GL Draw 技术拆解与二次开发指南

## 1. 文档目标

这份文档不是 API 翻译，而是基于仓库源码整理出的实现说明，重点回答下面几个问题：

- 这个库的整体技术架构是什么。
- 用户一次点击、拖拽、删除，是如何一步步变成 GeoJSON 更新和地图重绘的。
- 默认点、线、面、选择、顶点编辑这些能力分别是怎么实现的。
- 仓库里的矩形、圆、测地线、缩放旋转这些增强模式，是如何挂接进主框架的。
- 测试是怎么写的，后续你应该怎么补测试。
- 二次开发时应该优先改哪里，哪些地方最容易踩坑。

如果你打算基于这个库继续做业务定制，建议先看第 2、3、4、5、9、10 章。

---

## 2. 项目定位与整体认知

这个项目本质上是一个 `MapLibre GL JS` 的绘制控件，暴露为一个实现了 `IControl` 的类 `MapLibreDraw`。它的职责不是直接在地图上“画图形”，而是协调以下几个模块：

- 控件入口与公开 API：`src/index.ts`
- 配置标准化：`src/setup.ts`
- 运行时上下文：`src/context.ts`
- 事件分发与模式切换：`src/events.ts`
- 状态仓库：`src/store.ts`
- 内部 Feature 模型：`src/feature_types/*`
- 模式系统：`src/modes/*`
- 渲染桥接：`src/render.ts`
- UI 按钮与 map class 管理：`src/ui.ts`
- 几何辅助算法：`src/lib/*`

可以把它理解成一个典型的“状态机 + 渲染投影”架构：

1. `MapLibreDraw` 负责把自己挂到地图上，并暴露 `add/get/delete/changeMode` 这类 API。
2. `DrawEvents` 监听鼠标、触摸、键盘事件，把这些事件转交给当前 mode。
3. 当前 mode 决定“这次交互应该如何修改 store 中的 feature”。
4. `DrawStore` 存内部 feature、选中状态、脏标记、变更 id，并触发渲染。
5. `render()` 把内部 feature 投影成适合当前 mode 展示的 GeoJSON，再写回 `hot/cold` 两个 GeoJSON source。
6. MapLibre 根据 source 数据和样式层完成最终显示。

---

## 3. 目录与代码分层

### 3.1 核心源码目录

- `src/index.ts`
  对外类 `MapLibreDraw`，控制生命周期和公开方法。
- `src/context.ts`
  运行期对象容器，里面挂 `map/events/ui/store/options/parent`。
- `src/store.ts`
  内部状态中心。
- `src/events.ts`
  DOM/Map 事件入口、mode 切换入口。
- `src/render.ts`
  内部 feature 到地图 source 的同步器。
- `src/ui.ts`
  按钮、active 状态、容器 class 维护。
- `src/feature_types`
  Point、LineString、Polygon、Multi* 的内部模型。
- `src/modes`
  所有交互模式。
- `src/lib`
  选择器、点击判断、移动约束、中点/顶点辅助点等算法。
- `src/utils/geodesic`
  测地线相关几何计算。

### 3.2 配套目录

- `test`
  交互测试与测试工具。
- `playground`
  示例站点，主要用于演示扩展模式接入方式。
- `debug`
  较原始的实验代码。
- `markdown-files`
  原作者文档源文件。

---

## 4. 运行时主链路

这一章最关键，建议反复看。

### 4.1 初始化链路

入口在 [src/index.ts](D:\Vue Learn\maplibre-gl-draw\src\index.ts)。

创建 `new MapLibreDraw(options)` 时，只做两件事：

- `new DrawContext(options)`
- 在 `DrawContext` 内调用 `setupOptions()` 做默认配置合并

真正挂载到地图发生在 `onAdd(map)`：

1. 把 `map`、`events`、`ui`、`container`、`store` 填进 `ctx`
2. 创建按钮 UI
3. 如果启用 `boxSelect`，暂时接管部分地图交互状态
4. 地图加载后调用 `connect()`
5. `events.start()` 初始化默认 mode

`connect()` 内做三件事：

1. `addLayers()` 创建两个 GeoJSON source：`maplibre-gl-draw-hot` 和 `maplibre-gl-draw-cold`
2. 把样式层注册到地图
3. 挂载各种 map/container 事件监听

### 4.2 为什么有 hot / cold 两个 source

见 [src/render.ts](D:\Vue Learn\maplibre-gl-draw\src\render.ts)。

这是一个很核心的性能设计：

- `cold`：承载大部分稳定 feature
- `hot`：承载本次变更涉及的 feature

当 `store.isDirty = true` 时，全部 feature 都会进 `cold`。
当只是局部变更时，只把 changed ids 放进 `hot`，其余仍留在 `cold`。

这样做的意义：

- 避免每次交互都重建完整 FeatureCollection
- 让频繁拖拽编辑时的数据更新粒度更小

### 4.3 一次点击如何生效

以“simple_select 模式点击一个 feature”为例：

1. 地图触发 `mousedown/mouseup/click` 相关事件
2. [src/events.ts](D:\Vue Learn\maplibre-gl-draw\src\events.ts) 先通过 `getFeatureAtAndSetCursors()` 找到鼠标下的绘制对象
3. `featureTarget` 被挂到 event 上
4. `DrawEvents` 把事件转给当前 mode
5. mode 通过 `select/deselect/setSelected/changeMode` 改 store
6. store 标记 changed ids 并请求 render
7. render 把内部 feature 转成 display feature
8. 更新 GeoJSON source，地图重绘

### 4.4 模式切换如何生效

关键逻辑在：

- [src/events.ts](D:\Vue Learn\maplibre-gl-draw\src\events.ts)
- [src/modes/object_to_mode.ts](D:\Vue Learn\maplibre-gl-draw\src\modes\object_to_mode.ts)
- [src/lib/mode_handler.ts](D:\Vue Learn\maplibre-gl-draw\src\lib\mode_handler.ts)

过程如下：

1. `changeMode(name, opts)` 先停止当前 mode
2. 根据模式名取到 mode class
3. `objectToMode()` 把 class 封装成统一的 mode builder
4. `ModeHandler()` 为 mode 构造事件分发器
5. mode 的 `onSetup()` 返回的 state 会保存在实例上
6. 之后所有 `onClick/onDrag/onStop/toDisplayFeatures` 都围绕这个 state 运转

这个设计的优点是：

- 每个 mode 都是局部状态机
- mode 之间共享同一套上下文与 store
- 扩展 mode 时基本不需要修改主框架

---

## 5. 核心对象关系

### 5.1 DrawContext

见 [src/context.ts](D:\Vue Learn\maplibre-gl-draw\src\context.ts)。

`DrawContext` 很像依赖注入容器。所有核心模块共享同一个 `ctx`，避免层层传参。这里面最重要的字段有：

- `options`
- `map`
- `events`
- `ui`
- `store`
- `parent`

### 5.2 DrawStore

见 [src/store.ts](D:\Vue Learn\maplibre-gl-draw\src\store.ts)。

它管理 5 类状态：

- `_features`：内部 feature 实例字典
- `_featureIds`：所有 feature id 集
- `_selectedFeatureIds`：选中的 feature id 集
- `_selectedCoordinates`：选中的顶点路径
- `_changedFeatureIds`：需要增量刷新到 `hot` 的 feature id

额外还有：

- `isDirty`
- `sources.hot / sources.cold`
- `_mapInitialConfig`
- `_emitSelectionChange`

几个关键方法：

- `add()`：加入内部 feature
- `delete()`：删除 feature，并可选择是否触发 `draw.delete`
- `setSelected()/select()/deselect()`：维护选择状态
- `setSelectedCoordinates()`：维护 direct_select 里的顶点选择
- `featureChanged()`：标记局部变更
- `render()`：使用 `requestAnimationFrame` 去重渲染
- `createRenderBatch()`：批量 API 更新时合并渲染

一个很重要的细节：

`render()` 不只是刷新地图，还会在渲染后按需触发：

- `draw.selectionchange`
- `draw.render`

所以这个仓库里“渲染”同时也是很多事件的提交时机。

### 5.3 DrawEvents

见 [src/events.ts](D:\Vue Learn\maplibre-gl-draw\src\events.ts)。

它是整个运行时的事件中枢，做了 4 件事：

1. 绑定 map 与 DOM 事件
2. 识别 click / drag / tap
3. 把事件路由到当前 mode
4. 管理 `draw.modechange`、`draw.actionable` 等高层事件

关键点：

- `handleMouseMove()` 内部会区分普通移动和按键拖拽
- `handleMouseUp()` 会通过 `isClick()` 判断到底是 click 还是 drag 结束
- `handleTouchEnd()` 用 `isTap()` 做触屏判定
- `handleKeyDown()` 内部直接内建了快捷键模式切换和删除逻辑

### 5.4 DrawUI

见 [src/ui.ts](D:\Vue Learn\maplibre-gl-draw\src\ui.ts)。

它不是业务核心，但很重要：

- 创建工具按钮
- 维护 active button
- 给 map container 加 `mode-* / feature-* / mouse-*` class

这些 class 会影响光标态和样式定向。

### 5.5 Feat 体系

入口见：

- [src/feature_types/feature.ts](D:\Vue Learn\maplibre-gl-draw\src\feature_types\feature.ts)
- [src/features.ts](D:\Vue Learn\maplibre-gl-draw\src\features.ts)

`Feat` 是内部数据模型基类，不直接等于 GeoJSON，而是比 GeoJSON 多了一层行为封装。

它提供：

- `getCoordinates()`
- `setCoordinates()`
- `incomingCoords()`
- `changed()`
- `toGeoJSON()`
- `internal(mode)`

`internal(mode)` 很关键。它会给展示层补这些属性：

- `id`
- `meta`
- `meta:type`
- `active`
- `mode`
- `user_*` 前缀属性

这些属性不是标准 GeoJSON 的一部分，但它们决定了：

- 样式过滤
- 交互命中
- 顶点 / 中点 / feature 的区分
- 是否把用户属性暴露给 style filter

---

## 6. 几何模型实现细节

### 6.1 PointFeat

见 [src/feature_types/point.ts](D:\Vue Learn\maplibre-gl-draw\src\feature_types\point.ts)。

特点：

- 合法性判断非常简单，只要求 `[lng, lat]` 是两个数字
- `updateCoordinate()` 同时兼容两种签名
- `getCoordinate()` 直接返回整个点坐标

### 6.2 LineStringFeat

见 [src/feature_types/line_string.ts](D:\Vue Learn\maplibre-gl-draw\src\feature_types\line_string.ts)。

特点：

- 至少 2 个坐标才算合法
- 通过字符串 path 定位顶点，比如 `"0"`, `"1"`, `"2"`
- `addCoordinate/removeCoordinate/updateCoordinate` 直接对数组 splice / 赋值

### 6.3 PolygonFeat

见 [src/feature_types/polygon.ts](D:\Vue Learn\maplibre-gl-draw\src\feature_types\polygon.ts)。

这是一个很值得注意的实现：

- 内部存储的 ring **不闭合**
- 输出到 GeoJSON 时 `getCoordinates()` 会把首点补到尾部形成闭环
- `incomingCoords()` 也会把传入闭环坐标去掉最后一个重复点

这样做的好处是编辑时更自然：

- 不需要额外维护“首尾重复点”同步
- 顶点 path 更清晰，比如 `0.0`, `0.1`, `0.2`

### 6.4 MultiFeat

见 [src/feature_types/multi_feature.ts](D:\Vue Learn\maplibre-gl-draw\src\feature_types\multi_feature.ts)。

实现思路不是自己重新写一套 MultiPoint/MultiLineString/MultiPolygon 逻辑，而是：

1. 根据类型选底层 model
2. 把每个 sub-geometry 转成一个普通 feature model
3. 通过 path 转发方法调用

例如：

- `0.2` 表示第 0 个子图形的第 2 个点
- `1.0.3` 表示第 1 个子 polygon 的 ring 0 第 3 个点

这种设计非常利于复用单体几何的坐标编辑逻辑。

---

## 7. 渲染机制与 display feature

### 7.1 渲染不直接使用内部 feature

`render()` 每次会取出 store 内部 feature，然后调用：

- `feature.internal(mode)`
- `ctx.events.currentModeRender(featureInternal, push)`

其中 `currentModeRender()` 最终调用 mode 的 `toDisplayFeatures()`。

这意味着：

- mode 不只是处理交互
- mode 还决定当前 feature 该如何显示

### 7.2 一个内部 feature 可以渲染成多个 display feature

例如：

- 线、面在编辑态会额外生成 vertex
- direct_select 会生成 midpoint
- 圆模式会生成控制点

这就是 mode 系统强大的地方。地图上看到的点线面，不一定一一对应 store 里的 feature。

### 7.3 Supplementary Points

见：

- [src/lib/create_supplementary_points.ts](D:\Vue Learn\maplibre-gl-draw\src\lib\create_supplementary_points.ts)
- [src/lib/create_supplementary_points_circle.ts](D:\Vue Learn\maplibre-gl-draw\src\lib\create_supplementary_points_circle.ts)

这里负责给线、面、多几何生成：

- 顶点 vertex
- 中点 midpoint

核心价值：

- 顶点用于 direct_select
- 中点用于插入新点
- circle 模式可用四分点作为控制点

---

## 8. 选择与命中机制

### 8.1 featuresAt

见 [src/lib/features_at.ts](D:\Vue Learn\maplibre-gl-draw\src\lib\features_at.ts)。

命中流程：

1. 把事件点转成 bbox
2. 调用 `map.queryRenderedFeatures()`
3. 只保留 `meta in [feature, midpoint, vertex]`
4. 去重
5. 排序

这里的命中不是对原始业务 source，而是对 Draw 自己渲染出来的 layer/source 做命中。

### 8.2 clickBuffer / touchBuffer

`clickBuffer` 和 `touchBuffer` 是非常实用的参数。

- 鼠标默认 2px
- 触摸默认 25px

它们直接影响命中框大小，尤其在移动端和顶点编辑场景里很重要。

### 8.3 光标和 featureTarget

见 [src/lib/get_features_and_set_cursor.ts](D:\Vue Learn\maplibre-gl-draw\src\lib\get_features_and_set_cursor.ts)。

每次鼠标移动都会：

- 找出当前命中的 top feature
- 挂到 `event.featureTarget`
- 根据 active/meta/mode 更新 UI class 和 cursor

所以 mode 中大量逻辑都依赖 `e.featureTarget.properties.meta`。

---

## 9. 默认模式实现思路

### 9.1 simple_select

见 [src/modes/simple_select.ts](D:\Vue Learn\maplibre-gl-draw\src\modes\simple_select.ts)。

它是默认模式，负责：

- 选择 / 取消选择 feature
- shift 多选
- box select
- 拖动已选 feature
- 从普通选择切到 direct_select
- combine / uncombine / trash

几个关键点：

- 点击空白区域会清空选择
- 点击已选线或面会进入 `direct_select`
- 点击顶点也会进入 `direct_select`
- 拖拽用 `moveFeatures()` 批量平移
- `fireActionable()` 负责决定工具条上哪些动作可用

### 9.2 direct_select

见 [src/modes/direct_select.ts](D:\Vue Learn\maplibre-gl-draw\src\modes\direct_select.ts)。

这个模式的重点不是“选中 feature”，而是“编辑 feature 的坐标”。

状态里最重要的是：

- `featureId`
- `selectedCoordPaths`
- `dragMoveLocation`

行为包括：

- 点顶点：选中顶点
- 点中点：插入新顶点
- 拖顶点：改坐标
- 拖 feature 本体：整体平移
- Backspace/Delete：删选中顶点

一个细节很关键：

`selectedCoordPaths` 是字符串路径数组，而不是坐标值数组。这样在删除、插入、重绘之后仍能精确定位逻辑节点。

### 9.3 draw_point

见 [src/modes/draw_point.ts](D:\Vue Learn\maplibre-gl-draw\src\modes\draw_point.ts)。

实现非常直接：

1. `onSetup()` 先创建一个空 Point feature 放进 store
2. `onClick/onTap()` 用点击坐标更新它
3. 触发 `draw.create`
4. 切回 `simple_select`

如果 mode 提前退出且点还没落坐标，`onStop()` 会把这个临时点删掉。

### 9.4 draw_line_string

见 [src/modes/draw_line_string.ts](D:\Vue Learn\maplibre-gl-draw\src\modes\draw_line_string.ts)。

实现策略：

- 总是维护一个“当前移动中的临时尾点”
- 鼠标移动时不断更新临时尾点
- 点击时把临时尾点固化，并生成新的临时尾点
- 结束时把最后一个临时点删掉

支持一个很有价值的扩展能力：

- 传 `featureId + from` 可以在已有线的首尾继续延长

### 9.5 draw_polygon

见 [src/modes/draw_polygon.ts](D:\Vue Learn\maplibre-gl-draw\src\modes\draw_polygon.ts)。

实现逻辑与 draw_line_string 类似，但有两个差异：

- 内部是 polygon ring path，比如 `0.0`
- 在点数不足形成合法 polygon 前，会临时以 LineString 形态显示

结束逻辑同样是：

- 删除最后一个临时点
- 若合法则 `draw.create`
- 否则删掉并回到 `simple_select`

### 9.6 static

见 [src/modes/static_mode.ts](D:\Vue Learn\maplibre-gl-draw\src\modes\static_mode.ts)。

它本质是只显示，不交互：

- 不做选择
- 不做编辑
- `toDisplayFeatures()` 直接 display

这个模式适合只读场景。

---

## 10. 扩展模式实现思路

这个仓库的一个重点，不是只实现 Mapbox Draw 原生模式，而是把多种社区扩展模式整合进了统一框架。

### 10.1 矩形模式

见 [src/modes/draw_rectangle.ts](D:\Vue Learn\maplibre-gl-draw\src\modes\draw_rectangle.ts)。

思路是“两次点击定义包围盒”：

- 第一次点击记录起点
- 鼠标移动时根据起点和当前点实时生成矩形四角
- 第二次点击完成

本质仍然是写一个 Polygon，只是顶点计算方式换成了矩形推导。

### 10.2 Assisted Rectangle

见 [src/modes/draw_assisted_rectangle.ts](D:\Vue Learn\maplibre-gl-draw\src\modes\draw_assisted_rectangle.ts)。

这是三点矩形：

- 第一点确定起点
- 第二点确定第一条边方向
- 第三点通过垂线关系求出剩余两个点

实现里用了经纬度与米制之间的近似换算，用于做直角与旋转推导。

### 10.3 Circle 模式

见：

- [src/modes/circle/CircleMode.ts](D:\Vue Learn\maplibre-gl-draw\src\modes\circle\CircleMode.ts)
- [src/modes/circle/DragCircleMode.ts](D:\Vue Learn\maplibre-gl-draw\src\modes\circle\DragCircleMode.ts)
- [src/modes/circle/RadiusMode.ts](D:\Vue Learn\maplibre-gl-draw\src\modes\circle\RadiusMode.ts)

这几种圆模式都不是新增 Circle 几何类型，而是：

- 仍然输出 Polygon
- 在 `properties` 里挂 `isCircle`、`center`、`radiusInKm` 等附加语义

这是一个很实用的做法：

- 对 MapLibre 来说还是标准 GeoJSON Polygon
- 对业务来说又能保留“圆”的语义信息

### 10.4 Circle 选择/编辑覆写

见：

- [src/modes/circle/DirectModeOverride.ts](D:\Vue Learn\maplibre-gl-draw\src\modes\circle\DirectModeOverride.ts)
- [src/modes/circle/SimpleSelectModeOverride.ts](D:\Vue Learn\maplibre-gl-draw\src\modes\circle\SimpleSelectModeOverride.ts)

这些文件说明了一个很重要的扩展方式：

- 不一定新写一个完整 mode
- 可以继承原 mode，只覆写某几个行为

比如：

- 平移圆时不仅要移动 Polygon 顶点，还要同步移动 `properties.center`
- 拖圆控制点时要重算半径并重建圆 polygon

### 10.5 Scale / Rotate

见 [src/modes/scale_rotate.ts](D:\Vue Learn\maplibre-gl-draw\src\modes\scale_rotate.ts)。

这个模式是仓库里最复杂的扩展之一。

核心策略：

- 在普通顶点外再生成旋转点 / 缩放点
- 记录初始几何、旋转中心、缩放中心、各点距离
- 拖动时使用 turf 的 `transformRotate` / `transformScale`

它把“编辑几何坐标”升级成了“编辑几何变换”。

### 10.6 Geodetic 模式

见：

- [src/modes/geodetic/index.js](D:\Vue Learn\maplibre-gl-draw\src\modes\geodetic\index.js)
- [src/utils/geodesic/create_geodesic_geojson.js](D:\Vue Learn\maplibre-gl-draw\src\utils\geodesic\create_geodesic_geojson.js)

这套模式的思路很巧妙：

- 不改 store 内部原始几何
- 只在 `toDisplayFeatures()` 阶段，把 display geometry 替换成测地线近似结果

也就是说：

- 内部数据仍是普通点线面
- 地图上显示成 geodesic line / geodesic polygon / geodesic circle

这是一种“渲染层增强”而不是“数据层改造”。

---

## 11. 二次开发最重要的扩展点

### 11.1 增加自定义 mode

最标准的入口是：

- 继承 `ModeBase`
- 实现 `ModeInterface`
- 在 `new MapLibreDraw({ modes: { ...MapLibreDraw.modes, your_mode: YourMode } })` 中注入

然后通过 `Draw.changeMode("your_mode", opts)` 进入。

建议优先使用已有 mode 继承，而不是从零写：

- 想改选择行为，优先继承 `SimpleSelect`
- 想改顶点编辑，优先继承 `DirectSelect`
- 想改绘线，优先继承 `DrawLineString`
- 想改绘面，优先继承 `DrawPolygon`

### 11.2 增加新几何语义

如果你要做“矩形、圆、扇形、箭头、测距线”这类业务图形，推荐思路是：

- 数据层仍落标准 GeoJSON
- 语义放在 `properties`
- mode 层负责创建/编辑语义
- render 层负责把语义转为 display feature

这样兼容性最好，也最容易和现有 API 复用。

### 11.3 改样式

改样式主要看：

- [src/lib/theme.ts](D:\Vue Learn\maplibre-gl-draw\src\lib\theme.ts)
- `userProperties`

样式过滤经常依赖这些属性：

- `meta`
- `active`
- `mode`
- `user_*`

如果你要做业务态高亮，最稳妥的方法通常是：

1. 开启 `userProperties`
2. 在 feature property 上加业务字段
3. 用 style filter 读取 `user_xxx`

---

## 12. 测试体系怎么组织的

### 12.1 测试框架

配置见：

- [vitest.config.ts](D:\Vue Learn\maplibre-gl-draw\vitest.config.ts)
- [test/mock-browser.ts](D:\Vue Learn\maplibre-gl-draw\test\mock-browser.ts)

测试环境是：

- `vitest`
- `jsdom`
- `mock-browser`

另外还手动补了 `requestAnimationFrame` polyfill，因为 store.render 依赖它。

### 12.2 测试层次

这个仓库的测试分 4 层：

- API 层：`src/api.test.ts`
- Store / UI / Option 等单元测试：`src/*.test.ts`
- Feature type 与 lib 算法单元测试：`src/feature_types/*.test.ts`、`src/lib/*.test.ts`
- 真实交互链路测试：`test/interaction_events.test.ts`

这是一个比较健康的结构，因为既测纯逻辑，也测端到端交互。

### 12.3 Mock Map 的设计

见 [test/utils/create_map.ts](D:\Vue Learn\maplibre-gl-draw\test\utils\create_map.ts)。

它模拟了：

- `addControl`
- `loaded`
- `getContainer`
- `addSource/getSource/removeSource`
- `queryRenderedFeatures`
- 各种 map interaction 开关

这样测试不依赖真实 WebGL 地图，也能把大部分交互链路跑起来。

### 12.4 交互测试怎么写

见 [test/interaction_events.test.ts](D:\Vue Learn\maplibre-gl-draw\test\interaction_events.test.ts)。

这个文件非常值得参考，因为它几乎就是“交互规格说明书”。

测试方法是：

1. 建 map mock
2. 挂 draw control
3. 用 `makeMouseEvent`、`mouseClick`、键盘事件工具模拟用户动作
4. 用 `afterNextRender()` 等待渲染提交
5. 断言触发的 `draw.*` 事件及数据内容

它覆盖了：

- 点线面创建
- 选择与取消选择
- feature 拖动
- vertex 拖动
- midpoint 插点
- box select
- 键盘 Enter / Escape / Backspace
- API 调用不会错误触发交互事件

### 12.5 你后续应该怎么补测试

如果你扩展了一个新 mode，建议至少补三类测试：

1. 纯算法测试
   例如路径计算、控制点生成、几何变换、约束逻辑。
2. mode 单测
   重点测 `onSetup/onClick/onDrag/onStop/toDisplayFeatures`。
3. 交互测试
   从用户视角测 mode 切换、事件触发、最终 GeoJSON。

一个经验：

- 几何计算越复杂，越不要只写交互测试
- 纯数学逻辑最好拆成 `lib` 或 `utils` 再单测

---

## 13. 如何理解仓库里的关键测试文件

### 13.1 `src/api.test.ts`

重点验证：

- 对外 API 是否稳定
- add/set/delete/changeMode/combine/uncombine 的行为是否正确
- feature id、feature type 变更、属性更新等边界情况

### 13.2 `src/store.test.ts`

重点验证：

- store 的公共接口
- 选择状态维护
- render batch
- 地图交互配置存取

### 13.3 `src/options.test.ts`

重点验证：

- 默认选项
- controls 显隐合并
- styles 的 hot/cold 源注入

### 13.4 `src/ui.test.ts`

重点验证：

- map class 更新
- 按钮创建与激活状态
- 点击按钮是否调用正确事件入口

---

## 14. 构建与工程配置

### 14.1 TypeScript

见 [tsconfig.json](D:\Vue Learn\maplibre-gl-draw\tsconfig.json)。

几个特点：

- `moduleResolution: bundler`
- `allowImportingTsExtensions: true`
- 源码大量使用 `.ts` 后缀 import

### 14.2 打包

见 [rollup.config.js](D:\Vue Learn\maplibre-gl-draw\rollup.config.js)。

特点：

- Rollup 打 UMD
- 支持最小化和非最小化两个产物
- 入口是 `src/index.ts`

### 14.3 示例工程

`playground` 里的路由很有参考价值，尤其适合看“模式如何注入、如何通过自定义 UI 调用 mode”：

- [playground/src/routes/basic.tsx](D:\Vue Learn\maplibre-gl-draw\playground\src\routes\basic.tsx)
- [playground/src/routes/draw-rectangle.tsx](D:\Vue Learn\maplibre-gl-draw\playground\src\routes\draw-rectangle.tsx)
- [playground/src/routes/draw-assisted-rectangle.tsx](D:\Vue Learn\maplibre-gl-draw\playground\src\routes\draw-assisted-rectangle.tsx)
- [playground/src/routes/circle.tsx](D:\Vue Learn\maplibre-gl-draw\playground\src\routes\circle.tsx)
- [playground/src/routes/planar.tsx](D:\Vue Learn\maplibre-gl-draw\playground\src\routes\planar.tsx)
- [playground/src/routes/scale-rotate.tsx](D:\Vue Learn\maplibre-gl-draw\playground\src\routes\scale-rotate.tsx)

---

## 15. 二次开发建议

### 15.1 如果你想加业务属性

推荐做法：

- 用 `Draw.add()` / `setFeatureProperty()` 写入
- 打开 `userProperties`
- 在 style 里读取 `user_xxx`

### 15.2 如果你想自定义绘制流程

推荐顺序：

1. 先确认你是“新增几何语义”还是“改交互”
2. 优先继承最接近的 mode
3. 把几何计算下沉到 `lib` 或 `utils`
4. 补单测和交互测试

### 15.3 如果你想支持业务图形编辑

典型方式是：

- 主 feature 仍保存标准 GeoJSON
- mode 渲染时额外 display 控制点
- 通过控制点拖拽回写主 feature 或 properties

圆、旋转缩放模式已经提供了成熟范式。

### 15.4 如果你想做只读渲染

直接使用 `static` mode，或者在业务层限制 mode 切换入口。

---

## 16. 当前实现中值得注意的点

这部分是基于源码阅读后的工程判断，做二开时要重点关注。

### 16.1 模式能力很强，但很多扩展模式风格不完全统一

例如：

- 主体默认 mode 多为 TypeScript 风格较统一
- 一些扩展模式带有明显社区迁移痕迹
- geodetic 目录还是 `.js`
- 某些扩展模式 import 路径和编码风格与主干不完全一致

这意味着如果你要长期维护，建议逐步统一扩展模式的代码风格和类型定义。

### 16.2 Circle 语义与普通 Polygon 语义是混合存储的

这很实用，但也意味着：

- 不能仅凭 geometry.type 判断业务语义
- 你的业务代码需要同时检查 `properties.isCircle` 或同类字段

### 16.3 Polygon 内部不闭环

这是正确且高效的设计，但做二开时一定要记住：

- 内部编辑坐标和对外 GeoJSON 坐标不是同一形态
- 不要直接假设 `feature.coordinates` 就是合法 Polygon 输出

### 16.4 事件触发与渲染提交耦合较深

selection change 和 render event 是在 `store.render()` 的 RAF 回调里发出的。
这意味着：

- 交互测试经常需要等待下一帧
- 业务层如果监听 draw 事件，也要理解它们不是“同步立即发出”

---

## 17. 推荐阅读顺序

如果你要真正接手这个库，建议按这个顺序读源码：

1. [src/index.ts](D:\Vue Learn\maplibre-gl-draw\src\index.ts)
2. [src/setup.ts](D:\Vue Learn\maplibre-gl-draw\src\setup.ts)
3. [src/context.ts](D:\Vue Learn\maplibre-gl-draw\src\context.ts)
4. [src/store.ts](D:\Vue Learn\maplibre-gl-draw\src\store.ts)
5. [src/render.ts](D:\Vue Learn\maplibre-gl-draw\src\render.ts)
6. [src/events.ts](D:\Vue Learn\maplibre-gl-draw\src\events.ts)
7. [src/modes/object_to_mode.ts](D:\Vue Learn\maplibre-gl-draw\src\modes\object_to_mode.ts)
8. [src/lib/mode_handler.ts](D:\Vue Learn\maplibre-gl-draw\src\lib\mode_handler.ts)
9. [src/modes/simple_select.ts](D:\Vue Learn\maplibre-gl-draw\src\modes\simple_select.ts)
10. [src/modes/direct_select.ts](D:\Vue Learn\maplibre-gl-draw\src\modes\direct_select.ts)
11. [src/modes/draw_point.ts](D:\Vue Learn\maplibre-gl-draw\src\modes\draw_point.ts)
12. [src/modes/draw_line_string.ts](D:\Vue Learn\maplibre-gl-draw\src\modes\draw_line_string.ts)
13. [src/modes/draw_polygon.ts](D:\Vue Learn\maplibre-gl-draw\src\modes\draw_polygon.ts)
14. [src/feature_types/polygon.ts](D:\Vue Learn\maplibre-gl-draw\src\feature_types\polygon.ts)
15. [test/interaction_events.test.ts](D:\Vue Learn\maplibre-gl-draw\test\interaction_events.test.ts)
16. 再看 rectangle / circle / scale_rotate / geodetic 这些扩展模式

---

## 18. 结论

这个库的设计核心可以总结成一句话：

**用 mode 作为交互状态机，用 store 作为内部真实状态，用 render 把内部状态投影成地图展示状态。**

也正因为这样，它非常适合二次开发：

- 想扩新图形，可以扩 mode
- 想扩编辑手柄，可以改 `toDisplayFeatures`
- 想扩数据语义，可以挂 `properties`
- 想扩样式，可以用 `meta/active/mode/user_*`
- 想保障稳定性，可以沿用现有测试方式补交互测试

如果你后续准备继续做定制，最值得优先沉淀的是三件事：

- 统一扩展 mode 的代码风格与类型
- 为你的业务图形建立清晰的 `properties` 语义约定
- 把所有新增交互都补到 `interaction_events` 风格的测试里

