is received. To make this work, the following declaration of ResultEvent was added above the propertiesPanel method.

```
private class ResultEvent(val text:String,val result:Any) extends Event
```

The use of publish and having the change to commandArea happen in the event thread means that we can not have the thread created by actor put the GUI in an inconsistent state at a significant time, such as a redraw.

To really see the impact of this code you need to run DrawingMain and add a drawing, then try using the “freeze” command again. What you will find is that the GUI no longer freezes up. If you do “freeze 10” you can keep using the GUI and nothing will happen for ten seconds. At the end of the ten seconds, the output area will show the proper feedback to indicate that the command completed. You can even type in other commands while a freeze command is working. If the other commands finish before the end of the freeze time, their feedback in the output panel will come before that of freeze.

The other place where threading is significant for GUIs is during animation. The easiest, safe approach to doing animation in a GUI was introduced in chapter 12 where we created a javafx.swing.Timer and gave it an ActionListener. The ActionListener is a type from the Java event handling libraries so this code will run the timed code in the GUI event thread and not cause any threading problems. We will use this approach again in the following section.

# 21.8 Animated Bouncing Balls (Project Integration)

To illustrate the use of a javafx.swing.Timer in the drawing program we will make a new Drawable that shows balls bouncing around inside of a little box. While it is not really needed at this point, we will also make the code that moves the balls around execute in parallel using parallel collection functionality. Here is the code for this new class.

```
package scalabook.drawing

import java.awt.{Graphics2D,Color}
import java.awt.geom._
import swing._
import event._

class DrawBouncingBalls(p:DrawTransform,drawing:Drawing) extends DrawLeaf {
  val parent = p
  private var propPanel:Component = null
  private var (minSize, maxSize) = (0.01, 0.05)
  private val balls = Vector.fill(20){
    val size = minSize+math.random*(maxSize-minSize)
    new Ball(size=math.random*(1-2*size),size=math.random*(1-2*size),
      (math.random-0.5)*0.02,(math.random-0.5)*0.02,size)
  }
}

private case class Ball(x:Double,y:Double,vx:Double,vy:Double,size:Double)

private val timer = new javax.swing.Timer(100, Swing.ActionListener(e => {
  balls = (for(Ball(x,y,vx,vy,s) <- balls par) yield {
```