## 用法

1. 将组件拖动到任何需要响应拖拽的cc.Node上即可

## 事件(基于cc.Node)

|事件名|说明|
|---|---|
|TOUCH_START|触摸开始|
|TOUCH_MOVE|移动|
|TOUCH_END|触摸结束|

## 注意事项

该组件运行过程中,如遇多点触摸,则立即终止所有事件派发

所以和[GestureScale](wiki/GestureScale)同时使用时,需要注意冲突