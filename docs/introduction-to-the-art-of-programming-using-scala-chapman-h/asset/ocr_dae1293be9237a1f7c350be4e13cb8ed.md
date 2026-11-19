fixing a problem that you might not have even realized we had in code that was written earlier.

The code for DrawCircuit is not shown below. At a bit over 400 lines it is one of the longest pieces of code we have seen in the book. Data representing the circuit structure is passed in and built into an array named comps. There is also a mutable Int that can be edited through the GUI named speedMult. This is a speed multiplier for the animation of the circuits. Smaller values shorten the delay between when a wire value changes and when the gates actually flip. There are also a number of different transient variables that are used for the graphical user interaction.

```
package scalabook.drawing

import java.awt.{Graphics2D,Color}
import java.awt.geom._
import scala.swing._
import scala.swing.event._
import actors.Actor
import collection.mutable

class DrawCircuit(p:DrawTransform,
                  compData:Seq[DrawCircuit.CompData],
                  wireData:Seq[DrawCircuit.WireData],
                  private var speedMult:Int) extends DrawLeaf with Clickable {
  val parent = p
  private val comps = mutable.Buffer[CircuitComponent]()
  def setupComponents = {
    import DrawCircuit._
    val gridLinks = for(cd <- compData) yield {
      val (cc,ins) = (cd match {
        case SwitchData(x,y,s) => (new Switch(s,x,y),Seq[Int]())
        case GateData(t,x,y,in) => t match {
          case "or" => (new OrGate(x,y),in)
          case "and" => (new AndGate(x,y),in)
          case "not" => (new NotGate(x,y),in)
        }
      })
      comps += cc
      cc.start
      (cc,ins)
    }
    for((cc,in) <- gridLinks)
      for(i <- in.indices; if in(i)>=0) {
        comps(in(i)) match {
          case w:Wire => cc ! ConnectGateInput(20*i-10,w)
        }
      }
  }
}

setupComponents
@Transient private var propPanel:Component = null
@Transient private var speedField:TextField = null
@Transient private var clickAction:(MouseEvent,Double,Double)=>Unit = null
@Transient private var hoverComp:CircuitComponent = null
```