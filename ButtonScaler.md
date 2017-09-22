```typescript
const {ccclass, property} = cc._decorator;

@ccclass
export default class ButtonScaler extends cc.Component {
    @property({
        type: cc.Float
    })
    pressedScale: number = 0.9;

    @property({
        type: cc.Float
    })
    transDuration: number = 0.1;

    private initScale: number;
    private button: cc.Button;
    private scaleDownAction: cc.Action;
    private scaleUpAction: cc.Action;
    onLoad() {
        // init logic
        this.initScale = this.node.scale;
        this.button = this.getComponent(cc.Button);
        this.scaleDownAction = cc.scaleTo(this.transDuration, this.pressedScale);
        this.scaleUpAction = cc.scaleTo(this.transDuration, this.initScale); 
        this.node.on("touchstart", this.onTouchDown, this);
        this.node.on("touchend", this.onTouchUp, this);
        this.node.on("touchcancel", this.onTouchUp, this);
    }

    private onTouchDown(event: cc.Event) {
        this.node.stopAllActions();
        this.node.runAction(this.scaleDownAction);
    }

    private onTouchUp(event: cc.Event) {
        this.node.stopAllActions();
        this.node.runAction(this.scaleUpAction);
    }
}

```