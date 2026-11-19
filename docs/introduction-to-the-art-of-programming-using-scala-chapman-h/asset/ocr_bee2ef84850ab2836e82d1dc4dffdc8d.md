```
```scala
def act {
    loop {
        react {
            case FlipSwitch =>
                state = !state
                out ! SetWire(state)
                drawing.refresh
            case MoveTo(nx,ny) =>
                x = nx
                y = ny
            case GetPos => sender ! (x,y)
            case GetPosAndState => sender ! PositionAndState(x,y,state)
        }
    }
}

def toXML:xml.Node = <comp type="switch" x={x.toString} y={y.toString}>
    state={state.toString}/>
}
```
```

```
```scala
private case class WireChange(value:Boolean,wire:Wire)
private case class SetWire(value:Boolean)
private case class MoveTo(x:Double,y:Double)
private case class ConnectGateInput(y:Double,w:Wire)
private case class DisconnectWireOutput(g:Gate)
private case class DisconnectOut(g:Gate)
private case object GetPos
private case object GetPosAndState
private case object GetWires
private case object FlipSwitch
private case class PositionAndState(x:Double,y:Double,state:Boolean)
}
```
```

```
```scala
object DrawCircuit {
    def apply(p:DrawTransform = new DrawCircuit(p,Seq(),Seq(),20)
    def apply(p:DrawTransform,n:xml.Node) = {
        val compData = (n \\ "comp").map(cn => {
            val x = (cn \\ "@x").text.toDouble
            val y = (cn \\ "@y").text.toDouble
            (cn \\ "type").text match {
                case "switch" => SwitchState(x,y,(cn \\ "@state").text.toBoolean)
                case t => GateData(t, x, y, (cn \\ "in").map(_.text.toInt))
            }
        })
        val wireData = (n \\ "wire").map(wn => {
            val x = (wn \\ "@x").text.toDouble
            val y = (wn \\ "@y").text.toDouble
            val index = (wn \\ "index").text.toInt
            val state = (wn \\ "state").text.toBoolean
            WireData(index,x,y,state)
        })
        val speed = (n \\ "@speed").text.toInt
        new DrawCircuit(p,compData,wireData,speed)
    }
}
```
```