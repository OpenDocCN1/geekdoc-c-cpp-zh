
```
contents = swing.Button("Click Me")(Thread.sleep(10000))
}
frame.visible = true
readLine
```

If you click the button, it blocks the event thread from doing anything else for ten seconds. If you run this program you can click the button and see the effects. One effect is that the button will “stay down”. More interesting is seeing what happens if you try to close or resize the window. The close will not take effect until the end of the ten seconds. The window will not repaint itself during that time either.

To see this same effect on a larger scale, add the following line into the commands map in the Commands object in the project code.

```
"freeze" -> {(rest,d) => Thread.sleep(rest.trim.toInt*1000)}
```

Now you can run the drawing program, add a drawing, and enter the command “freeze 10”. After doing this, nothing you do in the GUI will take effect for ten seconds. This command will be useful in the next section as well to see how blocking the event thread impacts other things that happen in the GUI.

Much of this chapter has focused on the challenges associated with using threads. Those challenges remain for the threads associated with a GUI. As you just saw, keeping the event thread busy too long can lead to an unresponsive GUI. It is also risky to have other threads altering mutable data that is used by the event thread as that can lead to race conditions. This combination makes things a bit tricky because you need to have any significant work-load happen in a separate thread, but you should not have that other thread mutate values that are used for painting or event handling. Instead, you should have the other thread notify the GUI using events. This is what happens with calls to repaint. Instead of doing the paint in the thread that makes the call, it fires off an event that tells the GUI to do a paint.

All of the different GUI components are Publishers so they have a method called publish that takes an event. To see how we can use this, we can make the command processing in Drawing so that it does the work in a separate thread and notified the GUI using an event. Consider the following alteration to the commandField declaration in Drawing.

```
val commandField = new TextField() {
  listenTo(this)
  reactions += {
    case e:EditDone =>
      if(!text.isEmpty) {
        val t = text
        Actor.actor {
          publish(new ResultEvent(t,Commands(t,Drawing.this)))
        }
        text=""
      }
    case e:ResultEvent =>
      commandArea append ">" +e.text+"\n"+e.result+"\n"
  }
}
```

This code uses Actor.actor to start the command executing in a separate thread. When the command is finished, the result is bundled into a ResultEvent along with the text that was executed and that is published. The commandArea is updated when the ResultEvent is received. To make this work, the following declaration of ResultEvent was added above the propertiesPanel method.

```
private class ResultEvent(val text:String,val result:Any) extends Event
```

The use of publish and having the change to commandArea happen in the event thread means that we can not have the thread created by actor put the GUI in an inconsistent state at a significant time, such as a redraw.

To really see the impact of this code you need to run DrawingMain and add a drawing, then try using the “freeze” command again. What you will find is that the GUI no longer freezes up. If you do “freeze 10” you can keep using the GUI and nothing will happen for ten seconds. At the end of the ten seconds, the output area will show the proper feedback to indicate that the command completed. You can even type in other commands while a freeze command is working. If the other commands finish before the end of the freeze time, their feedback in the output panel will come before that of freeze.

The other place where threading is significant for GUIs is during animation. The easiest, safe approach to doing animation in a GUI was introduced in chapter 12 where we created a javax.swing.Timer and gave it an ActionListener. The ActionListener is a type from the Java event handling libraries so this code will run the timed code in the GUI event thread and not cause any threading problems. We will use this approach again in the following section.

## 21.8 Animated Bouncing Balls (Project Integration)

To illustrate the use of a javax.swing.Timer in the drawing program we will make a new Drawable that shows balls bouncing around inside of a little box. While it is not really needed at this point, we will also make the code that moves the balls around execute in parallel using parallel collection functionality. Here is the code for this new class.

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
    new Ball(x=math.random*(1-2*size), y=math.random*(1-2*size),
      (math.random-0.5)*0.02,(math.random-0.5)*0.02,size)
  }
}

private case class Ball(x:Double,y:Double,vx:Double,vy:Double,size:Double)

private val timer = new javax.swing.Timer(100, Swing.ActionListener(e => {
  balls = (for(Ball(x,y,vx,vy,s) <- balls par) yield {
    var nvy = vy + 0.01 // gravity
    var nvx = vx
    var nx = x+nvx
    var ny = y+nvy
    if(nx < s) {
      nx = 2*s-nx
      nvx = nvx.abs
    } else if(nx > 1.0 - s) {
      nx = 2.0-(nx+2*s)
      nvx = -nvx.abs
    }
    if(ny < s) {
      ny = 2*s-ny
      nvy = nvy.abs
    } else if(ny > 1.0 - s) {
      ny = 2.0-(ny+2*s)
      nvy = -nvy.abs
    }
    Ball(nx,ny,nvx,nvy,s)
  }).seq
  drawing.refresh
})
def draw(g:Graphics2D) {
  g.setPaint(Color.black)
  g.draw(new Rectangle2D.Double(0,0,100,100))
  g.setPaint(Color.green)
  for(Ball(x,y,_,_) <- balls) {
    g.fill(new Ellipse2D.Double((x-s)*100,(y-s)*100,s*200,s*200))
  }
}
def propertiesPanel() : Component = {
  if(propPanel==null) {
    propPanel = new BorderPanel {
      layout += new GridPanel(1,1) {
        val button = new Button("Start")
        button.action = Action("Start"){
          if(button.text == "Start"){
            timer.start()}
          button.text="Stop"
        } else {
          timer.stop()
          button.text="Start"
        }
      }
      contents += button
    } -> BorderPanel.Position.North
  }
  propPanel
}
override def toString = "Bouncing Balls"
}
```

The balls are represented by a case class called Ball. The box they are bouncing in goes from (0.0, 0.0) to (1.0, 1.0). The drawing scales that up by a factor of 100 so that it covers a reasonable range of pixels.

The properties panel includes a single button that controls the timer and alternates its text between ‘Start’ and ‘Stop’. The code to move the balls around is found in the timer itself, which is declared at the top of the class. Note the use of patterns on the case class to pull out values.

Currently this code does not have balls bouncing off of one another. That would add significant computation and potentially make the parallelism a real benefit. We will leave that as a task for a later chapter when we can talk about not just how to do it, but how to do it intelligently if the number of particles were to be very large.

## 21.9 End of Chapter Material

### 21.9.1 Summary of Concepts

- Multicore processors have become the norm and core counts are growing exponentially without increases in chip clock speed. This means that programs have to include parallelism to take full advantage of the hardware. Multithreading is on the primary ways to doing this.
- Through the Java libraries, Scala programs have access to basic thread operations. You can easily create instances of java.lang.Thread and start work running in the various threads.
- One of the main problems with threads is that they all access the same memory. That means that if different threads are mutating parts of the memory, you can have race conditions where the outcome of the computation depends on the details of thread handling.
- Another problem you run into with threads is that if you start pausing them to improve their cooperation, you run the risk of making a number of threads freeze up in a state called deadlock where they are all waiting around for the others to finish.
- The primary way of dealing with race conditions is through synchronization. Critical blocks of code where values are mutated can be synchronized. Only one thread can be executing code that is synchronized on a particular object at any given time. Unfortunately, synchronization is a bit slow and too much of it can lead to deadlock.
- Another way to control threads to help them work together is with wait and notifyAll. The wait method causes a thread to pause. It will stay paused until a notification wakes it up.
- The Thread class has other methods like sleep and yield that can be quite useful.
- There are many tasks that are common to a lot of parallel programs. For this reason, a concurrency library was added to Java in the java.util.concurrent package.
- Executors and ExecutorServices abstract away the task of picking a method
