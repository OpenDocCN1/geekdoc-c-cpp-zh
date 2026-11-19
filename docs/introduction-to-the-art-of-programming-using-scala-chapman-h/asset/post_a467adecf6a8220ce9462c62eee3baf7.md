
effort. Doing it well so that the resulting language is robust and has good performance is even harder.

Scala was designed to be highly scalable. One of the results of that effort is the ability to create libraries that look like they are language features and to create DSLs inside of Scala. The actor library is an example of this. Programming actors is programming in Scala, but if your only goal was to develop actor parallel tools, you could learn a particular subset of Scala and the actor library and get up and running fairly quickly. The applications you write in this way will benefit from the effort that has gone into making Scala robust and get the performance of Scala at the same time. Writing DSL libraries in Scala takes a deep knowledge of the Scala language using advanced features that are not covered in detail in this book, but it is still a lot easier than creating your own complete language.

If you want a DSL that is dynamic, that you can nest inside of an application, and you don't care so much about performance, the combinator parsers that were discussed in chapter 30 can be helpful. As we saw in that chapter, if you can write a Context-Free (CF) grammar for a language, you can get a combinator parser up and running fairly quickly. That language can then allow your users to write simple logic inside of your running programs.

### 34.3 Circuit Simulation

As was mentioned earlier, we will integrate actors into the drawing framework using the example of a circuit simulation. The gates in a circuit have the ability to do logical operations on incoming voltages. Gates do not flip instantly though. When the potential on an input wire changes, there is a short delay before the output wire adjusts to the appropriate voltage. We could simulate this process using a discrete event simulation like those we discussed in chapter 26. While that is a good rigorous way of doing this, it is an inherently serial approach while circuits are really very parallel. The approach taken here uses actors to capture parallelism.

This simulation is not going to be a highly efficient use of a multicore machine. That is largely because of the graphical updating. Instead, this is an example of using actors for event-based programming. Messages are passed between actors to represent events that occur in the circuit. For example, a wire is told when the gate that sets its voltage changes. That wire then sends messages to all the gates it is an input to about this new value. The goal here is to think about the circuit at the higher level of gates and wires and not worry about things like queues or threads.

The new DrawCircuit class will extend the Clickable trait that we first used with the DrawGraph. A fair bit of code is modeled after that class so that the user can add gates and switches, then connect wires by clicking on the drawing. There is a significant difference though. All values in the circuit components will be edited through messages. This includes the position of gates. In addition, the states of wires are queried using messages. This might seem like a small detail, but it makes the application more thread-safe. Recall that Graphical User Interface (GUI) events happen in a separate thread. When GUI events mutate values that are used by other threads, race conditions can occur. These race conditions are extremely hard to duplicate because they require user interaction. Actors give us a way of fixing a problem that you might not have even realized we had in code that was written earlier.

The code for DrawCircuit is not shown below. At a bit over 400 lines it is one of the longest pieces of code we have seen in the book. Data representing the circuit structure is passed in and built into an array named comps. There is also a mutable Int that can be edited through the GUI named speedMult. This is a speed multiplier for the animation of the circuits. Smaller values shorten the delay between when a wire value changes and when the gates actually flip. There are also a number of different transient variables that are used for the graphical user interaction.

```scala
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
@Transient private var startComp:Circuit.Component = null
@Transient private var (dx,dy) = (0.0, 0.0)
@Transient private var (sx,sy) = (0.0, 0.0)
def draw(g:Graphics2D) {
  val posAndState = comps.map(_ !? GetPosAndState match {
    case pas@PositionAndState(x,y,s) => pas
  })
def drawGate(gate:Gate) = {
  val (gx,gy) = gate !? GetPos match {
    case (x:Double,y:Double) => (x,y)
  }
  g.setPaint(if(gate == hoverComp) Color.red else Color.black)
  gate match {
    case og:OrGate =>
      val orPath = new GeneralPath()
      orPath.moveTo(-15*gx,-10*gy)
      orPath.quadTo(-5*gx,-10*gy,15*gx,0*gy)
      orPath.quadTo(5*gx,10*gy,-15*gx,10*gy)
      orPath.quadTo(-5*gx,0*gy,-15*gx,-10*gy)
      orPath.closePath()
      g.fill(orPath)
    case ag:AndGate =>
      g.fill(new Rectangle2D.Double(gx-15,gy-10,20,20))
      g.fill(new Arc2D.Double(gx-5,gy-10,20,20,-90,180,Arc2D.PIE))
    case ng:NotGate =>
      val triangle = new GeneralPath()
      triangle.moveTo(-15*gx,-10*gy)
      triangle.lineTo(10*gx,0*gy)
      triangle.lineTo(-15*gx,10*gy)
      triangle.closePath()
      g.fill(triangle)
      g.fill(new Ellipse2D.Double(gx+10,gy-2.5,5,5))
  }
  val (ins,outs) = gate !? GetWires match {
    case (i:List[Wire],o:List[Wire]) => (i,o)
  }
  for((iv,i) <- ins.zipWithIndex; if iv!=null) {
    val index = comps.indexOf(iv)
    g.setPaint(if(posAndState(index).state) Color.green else Color.black)
    g.draw(new Line2D.Double(posAndState(index).x, posAndState(index).y,
      gx-15, gy*2*i-10))
  }
  for((ow,i) <- outs.zipWithIndex) {
    val index = comps.indexOf(ow)
    g.setPaint(if(posAndState(index).state) Color.green else Color.black)
    g.draw(new Line2D.Double(posAndState(index).x, posAndState(index).y,
      gx+15, gy*2*i+1))
  }
  if(startComp!=null) {
    g.setPaint(Color.black)
    g.draw(new Line2D.Double(sx,sy,dx,dy))
  }
}
def drawWire(i: Int) {
  val PositionAndState(x,y,s) = posAndState(i)
  g.setPaint(if (s) Color.green else Color.black)
  g.fill(new Ellipse2D.Double(x-3,y-3,6,6))
  if(comps(i) == hoverComp) {
    g.setPaint(Color.red)
    g.fill(new Ellipse2D.Double(x-2,y-2,4,4))
  }
}
def drawSwitch(sw: Switch, i: Int) {
  val PositionAndState(x,y,s) = posAndState(i)
  g.setPaint(if (s) Color.green else Color.black)
  g.fill(new Rectangle2D.Double(x-4,y-4,8,8))
  if(sw==hoverComp) {
    g.setPaint(Color.red)
    g.fill(new Rectangle2D.Double(x-3,y-3,6,6))
  }
  val wIndex = comps.indexOf(sw.out)
  g.setPaint(if(posAndState(wIndex).state) Color.green else Color.black)
  g.draw(new Line2D.Double(posAndState(wIndex).x, posAndState(wIndex).y, x, y))
}

for((comp, i) <- comps.zipWithIndex) comp match {
  case g:Gate => drawGate(g)
  case w:Wire => drawWire(w)
  case s:Switch => drawSwitch(s,i)
}
def propertiesPanel() : Component = {
  if(propPanel == null) {
    import BorderPanel.Position._
    propPanel = new BorderPanel {
      val radioButtons = Seq(
        new RadioButton { action = Action("Add Switch") {
          clickAction = (x,y) => e match {
            case mc:MouseClicked =>
              val sw = new Switch(false,x,y)
              comps += sw
              sw.start
            case _ =>
          }
        } },
        new RadioButton { action = Action("Add And Gate") {
          clickAction = (x,y) => e match {
            case mc:MouseClicked =>
              val and = new AndGate(x,y)
              comps += and
              and.start
            case _ =>
          }
        } },
        new RadioButton { action = Action("Add Or Gate") {
```
