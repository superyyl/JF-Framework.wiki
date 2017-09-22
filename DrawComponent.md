## 用法

1. 拖拽绘画组件到cc.Node上
2. 在代码中调用相应绘画函数

## 方法

### 设置默认宽度

setLineWidth(width: number): void

### 获取默认宽度

getLineWidth(): number

### 设置默认颜色

setDrawColor(color: cc.Color): void

### 获取默认颜色

getDrawColor(): cc.Color

### 矩形

drawRect(origin: cc.Vec2, destination: cc.Vec2, fillColor: cc.Color, lineWidth?: number, lineColor?: cc.Color): void

|||
|---|---|
|origin|起始顶点|
|destination|目标顶点(与起始顶点为对角)|
|fillColor|填充色|

### 圆

drawCircle(center: cc.Vec2, radius: number, angle: number, segments: number, drawLineToCenter: boolean, lineWidth?: number, color?: cc.Color): void

|||
|---|---|
|center|圆心|
|radius|半径|
|angle|旋转弧度(π)|
|segments|线段数(越多越圆滑)|
|drawLineToCenter|是否连接圆心|

### 贝塞尔

drawQuadBezier(origin: cc.Vec2, control: cc.Vec2, destination: cc.Vec2, segments: number, lineWidth?: number, color?: cc.Color): void

|||
|---|---|
|origin|起始点|
|control|控制点|
|destination|目标点|
|segments|线段数(越多越圆滑)|

### 三阶贝塞尔

drawCubicBezier(origin: cc.Vec2, control1: cc.Vec2, control2: cc.Vec2, destination: cc.Vec2, segments: number, lineWidth?: number, color?: cc.Color): void

|||
|---|---|
|origin|起始点|
|control1|控制点1|
|control2|控制点2|
|destination|目标点|
|segments|线段数(越多越圆滑)|

### Catmull-Rom样条

drawCatmullRom(points: cc.Vec2[], segments: number, lineWidth?: number, color?: cc.Color): void

|||
|---|---|
|points|一组控制点|
|segments|线段数(越多越圆滑)|

### 基数样条

drawCardinalSpline(config: cc.Vec2[], tension: number, segments: number, lineWidth: number, color: cc.Color): void

|||
|---|---|
|config|一组控制点|
|tension|样条张力|
|segments|线段数(越多越圆滑)|

### 点

drawDot(pos: cc.Vec2, radius: number, color: cc.Color): void

|||
|---|---|
|pos|位置|
|radius|半径|
|color|颜色|

### 线段

drawSegment(from: cc.Vec2, to: cc.Vec2, lineWidth?: number, color?: cc.Color): void

|||
|---|---|
|from|起点|
|to|终点|

### 多边形

drawPoly(verts: cc.Vec2[], fillColor: cc.Color, borderWidth: number, borderColor: cc.Color): void

|||
|---|---|
|verts|顶点数组|
|fillColor|填充颜色|
|borderWidth|边界宽|
|borderColor|边界颜色|