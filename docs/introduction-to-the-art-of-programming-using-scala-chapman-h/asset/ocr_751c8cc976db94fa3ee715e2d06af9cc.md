```
class DrawBouncingBalls(p:DrawBouncingBalls.Ball) extends DrawLeaf {
    private var balls:Vector[DrawBouncingBalls.Ball])
    val parent = p
    @Transient private var propPanel:Component = null
    @Transient private var ITimer:Timer = null

    private def timer = {
        if(ITimer==null) {
            1Timer = new Timer(100,Swing.ActionListener(e => {
                balls = (for(DrawBouncingBalls.Ball(x,y,vx,vy,s) <- balls par) yield {
                    var vx = vx + 0.01 // gravity
                    var nvx = vx
                    var nx = x+vx
                    var ny = y+vy
                    if(nx<0.0) {
                        nx = 2*s-nx
                        nvx = nvx.abs
                    } else if(nx+s>1.0) {
                        nx = 2.0-(nx+2*s)
                        nvx = -nvx.abs
                    }
                    if(ny<0.0) {
                        ny = 2*s-ny
                        nvy = nvy.abs
                    } else if(ny+s>1.0) {
                        ny = 2.0-(ny+2*s)
                        nvy = -nvx.abs
                    }
                    DrawBouncingBalls.Ball(nx,ny,nvx,nvy,s)
                }).seq
                drawing.refresh
            }))
        }
        ITimer
    }
```

```
def draw(g:Graphics2D) {
    g.setPaint(Color.black)
    g.draw(new Rectangle2D.Double(0,0,100,100))
    g.setPaint(Color.green)
    for(DrawBouncingBalls.Ball(x,y,_,_,s) <- balls) {
        g.fill(new Ellipse2D.Double((x-s)*100,(y-s)*100,s*200,s*200))
    }
}
```

```
def propertiesPanel() : Component = {
    if(propPanel==null) {
        propPanel = new BorderPanel {
            layout += new GridPanel(1,1) {
                val button = new Button("Start")
                button.action = Action("Start"){
                    if(button.text == "Start") {
                        timer.start()
                        button.text="Stop"
                    } else {
```