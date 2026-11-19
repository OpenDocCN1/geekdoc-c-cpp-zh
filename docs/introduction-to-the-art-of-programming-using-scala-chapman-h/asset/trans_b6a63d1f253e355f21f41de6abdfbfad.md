

这些方法相当简单直接。在这段代码中可能引人注目的唯一一点是对 parent 的抽象声明。getParent 方法在此定义，并且必须能够返回某个值。然而，特质（trait）不能接受参数，因此我们确保子类型提供值的方式是在其中放入一个抽象 val。我们可以通过查看 DrawRectangle 来了解这如何运作。

```
* Returns null for any input.
*/
def getChildAt(childIndex : Int) : Drawable = null

/**
 * Returns 0.
 */
def getChildCount : Int = 0

/**
 * Returns -1 for any input.
 *
 * @param node : TreeNode
 */
def getIndex(node : TreeNode) : Int = -1

/**
 * Returns the parent of the current node.
 */
def getParent : DrawTransform = parent

/**
 * Returns true.
 */
def isLeaf : Boolean = true
}
```

DrawRectangle 是一个类这一事实意味着它可以接受父对象作为参数。它在类中做的第一件事是定义抽象的 parent 成员，并将其赋值为传入的值。在此之后是一些成员声明和方法。首先是一个简单的 draw 方法，接着是 propertiesPanel，它与我们在 DrawTransform 中看到的类似，只是它是为矩形的设置构建的。最后，我们为了 GUI 的目的重写了 toString。

```
package scalabook.drawing

import java.awt.Graphics2D
import java.awt.Color
import java.awt.geom.Rectangle2D
import swing._
import event._

/**
 * A Drawable that displays a filled colored rectangle.
 *
 */
class DrawRectangle(p:DrawTransform) extends DrawLeaf {
  val parent = p
  private var propPanel:Component = null
  private var color = Color.black
  private var width = 100.0
  private var height = 100.0

  /**
   * Draws a rectangle.
   *
   * @param g the Graphics2D object that is drawn to.
   */
  def draw(g:Graphics2D) {
    g.setPaint(color)
    g.fill(new Rectangle2D.Double(0,0,width,height))
  }

  /**
   * Returns a Component for editing the settings of this object.
   *
   * @return a GUI component for editing the settings of the rectangle.
   */
  def propertiesPanel() : Component = {
    if(propPanel == null) {
      propPanel = new BorderPanel {
        layout += new BorderPanel {
          layout += new GridPanel(2,1) {
            contents += new Label("Width")
            contents += new Label("Height")
          } -> BorderPanel.Position.West
          layout += new GridPanel(2,1) {
            contents += new TextField(width.toString) {
              listenTo(this)
              reactions += { case e:EditDone => width = text.toDouble }
            }
            contents += new TextField(height.toString) {
              listenTo(this)
              reactions += { case e:EditDone => height = text.toDouble }
            }
          } -> BorderPanel.Position.Center
        } -> BorderPanel.Position.North
        layout += Button("Select Color") {
          val newColor = javax.swing.JColorChooser.showDialog(peer,"Select Color","color")
          if(newColor!=null) color=newColor
        } -> BorderPanel.Position.South
      }
      propPanel
    }
  }

  override def toString() = "Rectangle"
}
```

DrawEllipse 类型基本上与 DrawRectangle 类型相同，区别在于 draw 方法在 Ellipse2D 上调用 fill。由于有这么多共同代码，你可能会期望可以抽象掉这一差异，并为 DrawRectangle 和 DrawEllipse 使用单一类。确实可以这样做。此处未这样做是因为我们想要演示继承。做得更好被留作学生的练习。

## 19.3.2 与 Drawing 的集成

这些不同类型的代码在被用于 Drawing 的代码之前对我们没有任何作用。要进行简单测试，你可以更改 root 和 tree 的声明，并在 Drawing 中在它们之后添加一行，如下所示。

```
private val root = new DrawTransform(null)
private val tree = new javax.swing.JTree(root)
root.addChild(new DrawRectangle(root))
```

使用这段代码，你将得到一个带有一个矩形子项的 DrawTransform 用于绘图。如果你运行程序并新建一个绘图，树也应该显示此内容，而不是显示默认内容，且绘图部分应显示一个 100 乘 100 像素的黑色矩形。这仍然不会显示属性面板或允许我们更改绘图中的任何内容。为此，我们需要添加更多代码。

以下是 Drawing 的完整版本，其中包含用于添加和删除新 Drawable 对象的按钮，以及对树单击的响应，以便显示所点击项的属性面板。

```
package scalabook.drawing

import swing._
import javax.swing.event._

/**
 * This type represents a Drawing that you can have open in the program.
 */
class Drawing {
  private val drawPanel = new DrawPanel
  private var propPanel:Component = null
  private val root = new DrawTransform(null)
  private val tree = new javax.swing.JTree(root)
}

/**
 * Returns a panel that displays the properties for this drawing.
 *
 * @return A Component that can be put into a GUI.
 */
def propertiesPanel = {
  if(propPanel == null) {
    val commandArea = new TextArea()
    commandArea.editable = false
    val commandField = new TextField()
    val commandPanel = new BorderPanel {
      layout += commandField -> BorderPanel.Position.North
      layout ++= commandField -> BorderPanel.Position.Center
      layout ++= new ScrollPane(commandArea) -> BorderPanel.Position.Center
      preferredSize = new Dimension(500,200)
    }

    val drawProps = new GridPanel(1,1)

    propPanel = new SplitPane(Orientation.Vertical,
      new GridPanel(2,1) {
        contents ++= new BorderPanel {
          layout ++= new GridPanel(1,2) {
            contents += Button("Add"){
              executeOnSelection(d => addTo(d), addTo(root))
            }
            contents += Button("Remove"){
              executeOnSelection(d => remove(d))
            }
          } -> BorderPanel.Position.North
          layout = new ScrollPane(new Component {
            override lazy val peer = tree
            tree.addTreeSelectionListener(new TreeSelectionListener {
              def valueChanged(e:TreeSelectionEvent) {
                executeOnSelection(d => {
                  drawProps.contents.clear()
                  drawProps.contents += d.propertiesPanel
                  drawProps.revalidate
                  drawProps.repaint
                })
              }
            })
          }) -> BorderPanel.Position.Center
          contents += new ScrollPane(drawProps)
        }
        new SplitPane(Orientation.Horizontal,
          new ScrollPane(drawPanel),
          commandPanel))
      }
    propPanel
  }
}

private def executeOnSelection(f: Drawable=>Unit, default: =>Unit = {}) {
  val path = tree.getSelectionPath
  if(path!=null) {
    val last = path.getLastPathComponent match {
      case drawable:Drawable if(drawable!=null)=> 
        f(drawable)
      case _ =>
    }
  } else default
}

private def addTo(d:Drawable) = {
  assert(d!=null)
  val parent = d match {
    case dt:DrawTransform => dt
    case _ => d.getParent
  }
  val options = Seq("Ellipse", "Rectangle", "Transform")
  val choice = Dialog.showInput(propPanel,
    "What do you want to add?", "Draw Type", Dialog.Message.Question,
    null, options, options(0))
  if(choice.nonEmpty) {
    parent.addChild(options.indexOf(choice.get) match {
      case 0 => new DrawEllipse(parent)
      case 1 => new DrawRectangle(parent)
      case _ => new DrawTransform(parent)
    })
  }
})
drawPanel.repaint
tree.getModel match {
  case m:javax.swing.tree.DefaultTreeModel => m.reload
  case _ =>
}
}
}
```

```
private def remove(d:Drawable) {
  assert(d!=null)
  if(d.getParent!=null) {
    d.getParent.removeChild(d)
    drawPanel.repaint
    tree.getModel match {
      case m:javax.swing.tree.DefaultTreeModel => m.reload
      case _ =>
    }
  }
}
```

```
private class DrawPanel extends Panel {
  override def paint(g:Graphics2D) {
    g.setPaint(java.awt.Color.white)
    g.fillRect(0,0,size.width,size.height)
    root.draw(g)
  }
}
```

添加 executeOnSelection 方法是因为添加、删除和选择都需要查找当前选定项并对其执行操作。它被移至一个方法以防止重复。添加 addTo 和 remove 方法是因为它们较长，且不将它们深嵌套在函数字面量中可以改善代码结构。此外，addTo 在两个位置被调用，因此拥有该方法可以防止代码重复。

如果你将此代码放入 Eclipse 或尝试编译它，你会发现 addTo 和 remove 中都有错误。这些错误的发生是因为 getParent 方法返回 TreeNode 类型，而 TreeNode 没有 removeChild 或 addChild 方法。考虑到 DrawRectangle 和 DrawLeaf 类型都声明从 getParent 返回 DrawTransform 且它确实具有这些方法，这个错误可能会让你困惑。问题的根源在于传入这两个方法的值被声明为 Drawable，而 getParent 方法未在 Drawable 中定义，因此它自动获得了 TreeNode 中的内容。要修复此问题，我们需要向 Drawable 添加以下代码行。

```
override def getParent : DrawTransform
```

请注意，仅因为我们创建的每个 Drawable 子类型都返回 DrawTransform，并不意味着可以安全地假设所有子类型都会这样做。如果没有这行代码，我们很容易创建另一个直接继承自 Drawable 的类，其 getParent 返回其他类型的 TreeNode。这行代码是必需的，以确保任何此类尝试都会导致语法错误。

输入到目前为止构建的代码，或从本书网站下载它，然后运行它。玩转它以了解它的功能，并仔细阅读以了解其工作原理。存在缺失的内容以及我们可能不希望的行为。这个项目

