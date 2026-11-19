
## 28.3 图遍历

迷宫是一种称为图的非常通用的数据结构的特例。如果你画一堆点并在它们之间画线，你就创建了一个图。如果你正在跟随本章末尾的项目，你很可能在编写的代码中有一种图的形式。例如，多人文本游戏中有通过出口连接的房间。这是一个图的例子。对于图形游戏，你可能有不同的房间/关卡，它们之间有门或其他连接。这也是一个图。

使用我们为迷宫创建的代码基础，创建一个用户可以通过点击图画进行交互的 DrawGraph 类型并不太难。完整的代码如下所示。它相当长，很大程度上是因为可以交互式地编辑图。有一个文本字段可用于为添加到图中的边输入整数权重。

```scala
package scalabook.drawing

import java.awt.{Graphics2D,Color}
import java.awt.geom._
import scala.swing._
import scala.swing.event._
import actors.Actor
import collection.mutable

class DrawGraph(p:DrawTransform,nloc:Seq[Point2D],edges:Seq[(Int,Int,Int)],en:Int)
  extends DrawLeaf with Clickable {
  val parent = p
  import DrawGraph.{Node,Edge}
  private val nodes = mutable.Buffer[Node]()
  for(p <- nloc) nodes += new Node(p.getX(),p.getY())
  for((f,t,w) <- edges) nodes(f).edges ::= new Edge(nodes(f),nodes(t),w)
  private var endNode = if(en==0) {
    if(nodes!=null) nodes(0) else null
  } else nodes(en)
  @Transient private var propPanel:Component = null
  @Transient private var weight:TextField = null
  @Transient private var clickAction:(MouseEvent,Double,Double)=>Unit = null
  @Transient private var hoverNode:Node = null
  @Transient private var hoverEdge:Edge = null
  @Transient private var startNode:Node = null
  @Transient private var (dx,dy) = (0.0, 0.0)
  @Transient private var pathSet:Set[Node] = null

  def draw(g:Graphics2D) {
    def drawNode(n:Node) {
      g.setColor(if(n == endNode) Color.green else Color.black)
      g.fill(new Ellipse2D.Double(n.x-5,n.y-5,10,10))
      if(n == hoverNode) {
        g.setColor(Color.red)
        g.fill(new Ellipse2D.Double(n.x-4,n.y-4,8,8))
      }
    }

    def drawEdge(e: Edge) {
      g.setColor(if (e == hoverEdge) Color.red else Color.black)
      g.draw(new Line2D.Double(e.from.x,e.from.y,e.to.x,e.to.y))
      g.drawString(e.weight.toString,0.5f*(e.from.x+e.to.x).toFloat,
        0.5f*(e.from.y+e.to.y).toFloat)
    }

    for(n <- nodes) {
      drawNode(n)
      for(e <- n.edges; if(nodes.indexOf(e.from)<nodes.indexOf(e.to))) {
        drawEdge(e)
      }
      g.setPaint(Color.black)
      if(startNode == null) g.draw(new Line2D.Double(startNode.x,startNode.y,dx,dy))
    }
    if(pathSet != null) {
      g.setPaint(Color.blue)
      for(n <- pathSet) {
        g.fill(new Ellipse2D.Double(n.x-2,n.y-2,4,4))
      }
    }
  }

  def propertiesPanel() : Component = {
    if(propPanel == null) {
      import BorderPanel.Position._
      propPanel = new BorderPanel {
        val radioButtons = Seq(
          new RadioButton { action = Action("Add Node") {
            clickAction = (e,x,y) => e match {
              case mc:MouseClicked =>
                nodes += new Node(x,y)
                if(nodes.length == 1) endNode = nodes(0)
              case _ =>
            }
          } },
          new RadioButton { action = Action("Add Edge") {
            clickAction = (e,x,y) => e match {
              case mp:MousePressed =>
                if(hoverNode == null) {
                  startNode = hoverNode
                  dx = startNode.x
                  dy = startNode.y
                }
              case mp:MouseDragged =>
                if(startNode == null) {
                  dx = x
                  dy = y
                }
              case mp:MouseReleased =>
                if(startNode != null && hoverNode != null) {
                  startNode.edges ::= new Edge(startNode,hoverNode,weight.text.toInt)
                  hoverNode.edges ::= new Edge(hoverNode,startNode,weight.text.toInt)
                }
                startNode = null
              case _ =>
            }
          } },
          new RadioButton { action = Action("Move Node") {
            clickAction = (e,x,y) => e match {
              case mp:MousePressed =>
                if(hoverNode != null) {
                  startNode = hoverNode
                  dx = startNode.x
                  dy = startNode.y
                }
              case mp:MouseDragged =>
                if(startNode != null) {
                  startNode.x = x
                  startNode.y = y
                  dx = x
                  dy = y
                }
              case mp:MouseReleased =>
                if(startNode != null && hoverNode != null) {
                  startNode.x = x
                  startNode.y = y
                }
                startNode = null
              case _ =>
            }
          } },
          new RadioButton { action = Action("Remove") {
            clickAction = (e,x,y) => e match {
              case mc:MouseClicked =>
                if(hoverNode != null) {
                  nodes -= hoverNode
                  for(n <- nodes) n.edges = n.edges.filter(_.to != hoverNode)
                  if(hoverNode == endNode && nodes.nonEmpty) endNode = nodes(0)
                  pathSet = null
                } else if(hoverEdge != null) {
                  hoverEdge.from.edges = hoverEdge.from.edges.filterNot(_ == hoverEdge)
                  hoverEdge.to.edges = hoverEdge.to.edges.filterNot(_ == hoverEdge)
                }
              case _ =>
            }
          } },
          new RadioButton { action = Action("Set End") {
            clickAction = (e,x,y) => e match {
              case mc:MouseClicked =>
                if(hoverNode != null) {
                  endNode = hoverNode
                }
              case _ =>
            }
          } },
          new RadioButton { action = Action("Reachable") {
            clickAction = (e,x,y) => e match {
              case mc:MouseClicked =>
                if(hoverNode != null) Actor.actor {
                  if(endNode != null) {
                    Dialog.showMessage(propPanel,"The end node is"+
                      (if(canReach(hoverNode,mutable.Set())) "" else " not ")+"reachable.")
                  } else Dialog.showMessage(propPanel,"There must be an end node.")
                }
              case _ =>
            }
          } },
          new RadioButton { action = Action("Shortest Path") {
            clickAction = (e,x,y) => e match {
              case mc:MouseClicked =>
                if(hoverNode != null) Actor.actor {
                  if(endNode != null) {
                    shortestPath(hoverNode,Set()) match {
                      case None =>
                        Dialog.showMessage(propPanel,"There is no path.")
                      case Some((len,ps)) =>
                        Dialog.showMessage(propPanel,"There is a path of length "+len+". ")
                        pathSet = ps
                        drawing.refresh
                    }
                  } else Dialog.showMessage(propPanel,"There must be an end node.")
                }
              case _ =>
            }
          } }
        )
        val group = new ButtonGroup(radioButtons:_*)
        layout += (new GridPanel(radioButtons.length+1,1) {
          radioButtons.foreach(rb => contents += rb)
          weight = new TextField("1")
          contents += weight
        } -> North)
        propPanel
      }
    }
  }
  override def toString() = "Graph"
  def toXML : xml.Node = {
    <drawGraph en={nodes.indexOf(endNode).toString}>
      {nodes.map(n => <node x={n.x.toString} y={n.y.toString}/>)}
      {for(n <- nodes; e <- n.edges) yield
        <edge from={nodes.indexOf(e.from).toString}
          to={nodes.indexOf(e.to).toString} weight={e.weight.toString}/>
      }
    </drawGraph>
  }

  def react(evt:Event,cx:Double,cy:Double) {
    evt match {
      case me:MouseEvent =>
        hoverNode = null
        hoverEdge = null
        var lastDist = 1e100
        for(n <- nodes) {
          val dx = cx-n.x
          val dy = cy-n.y
          val dist = math.sqrt(dx*dx+dy*dy)
          if(dist < 10 && dist < lastDist) {
            hoverNode = n
            lastDist = dist
          }
        }
        if(lastDist > 3) for(n <- nodes; e <- n.edges;
          if(nodes.indexOf(e.from) < nodes.indexOf(e.to))) {
          val line = new Line2D.Double(e.from.x,e.from.y,e.to.x,e.to.y)
          val adist = line.ptSegDist(me.point).abs
          if(adist < 5 && adist < lastDist) {
            hoverEdge = e
          }
        }
        if(hoverNode != null) hoverEdge = null
        if(clickAction != null) clickAction(me,cx,cy)
        drawing.refresh
      case _ =>
    }
  }

  private def canReach(n:Node,visited:mutable.Set[Node]):Boolean = {
    if(n == endNode) true
    else if(visited(n)) false
    else {
      visited += n
      n.edges.exists(e => canReach(e.to,visited))
    }
  }

  private def shortestPath(n:Node,visited:Set[Node]):Option[(Int,Set[Node])] = {
    if(n == endNode) Some(0 -> visited)
    else if(visited(n)) None
    else {
      val newVisited = visited + n
      n.edges.foldLeft(None:Option[(Int,Set[Node])])((last,e) => {
        (last,shortestPath(e.to,newVisited)) match {
          case (None,Some(len,v)) => Some(len+e.weight,v)
          case (_,None) => last
          case (Some(len1,_), Some(len2,v)) =>
            if(len1 < len2 + e.weight) last
            else Some(len2 + e.weight,v)
        }
      })
    }
  }
}
```

