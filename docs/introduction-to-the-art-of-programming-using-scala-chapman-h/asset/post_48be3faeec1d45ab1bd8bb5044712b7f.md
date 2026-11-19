
```scala
trait Clickable {
  @Transient private var lReactor:Reactor = null
  @Transient protected var lastTransform:AffineTransform = null

  def reactor = {
    if(lReactor == null) {
      lReactor = new Reactor() {
        lReactor.reactions += {
          case me:MouseEvent =>
            val dest = new Point2D.Double
            lastTransform.inverseTransform(me.point,dest)
            react(me,dest.x,dest.y)
        }
      }
      lastTransform = new AffineTransform
    }
    lReactor
  }

  def react(evt:Event,cx:Double,cy:Double)
}
```

The idea is that this trait should be inherited by any drawable that we want the user to be able to interact with using the mouse. The call to `inverseTransform` takes a click location from the screen coordinates to the coordinates of that drawable. In order to make this work, the line `lastTransform = g.getTransform()` has to be included in the `draw` method of that drawable.

The trait itself includes code for making a `Reactor` that deals well with serialization and keeps track of the transform the drawable was last drawn with. It also provides a special type that we can look for in the Drawing to determine if mouse information should be sent somewhere. To make this work, the following code has to be added to `Drawing`.

```
// This was added in the declarations at the top.
@Transient private var currentReactor:Reactor = null

// It is used in this code that was added at the end of the executedOnSelection
// code in the TreeSelectionListener.
if(currentReactor != null) {
  currentReactor.deafen(drawPanel.mouse.moves,
    drawPanel.mouse.clicks,
    drawPanel.mouse.wheel)
}

d match {
  case r:Clickable =>
    currentReactor = r.reactor
    currentReactor.listenTo(drawPanel.mouse.moves,
      drawPanel.mouse.clicks,
      drawPanel.mouse.wheel)
  case _ =>
}
```

The type information is significant for the match expression that checks if the selected Drawable is a subtype of `Clickable`. If it is, it remembers the reactor and sets it to listen for mouse events on the panel. When something else is selected, this reactor will be made deaf to those events.

Instead of creating a `Clickable` type, it is tempting to simply have the drawable inherit from Reactor directly. Indeed, this is what the author did originally. However, that breaks serialization as the Reactor type includes a link to non-serializable data. The code was reworked with the newly created Clickable trait to fix serialization, and it had the added benefit of allowing the transformation code to be consolidated. The full Event is passed through to the react method to allow matching as well as to provide screen coordinates in case those are desired.

Inside of the DrawMaze class, the react method uses integer division to find the block that was clicked, then uses a function variable called clickAction to determine what happens on a click. The value of clickAction is set when the user selects a radio button from the properties panel. This approach abstracts the behavior away from the react method and puts it directly into the radio button code so that the names shown to the user and the code for the behaviors are adjacent. Note that the path finding calls Actor.actor to run in a separate thread because those actions can take a significant amount of time, and we want the event handling thread free to repaint for the animations.

## 28.2.3 Optimizing the Maze

If you played around with the maze some back in chapter 15 or with this code here, you might have noticed something. If you keep taking out wall after wall and run the shortest path function, as you remove walls, the function will start to run more and more slowly. At a certain point, you will make the maze empty enough that the function will take longer than you have the patience to let it run. This happens because the basic algorithm tests all possible paths to find the shortest. The number of possible paths is extremely large for an empty maze. The DrawMaze allows you to change the size as well. A 10 by 10 maze is sufficient to take many times longer than a human life if left empty, going to 20 by 20 or larger makes things far worse.

There are ways around this. The way we will discuss here makes the breadcrumbs smarter so that they can provide additional information so that paths which have no chance of being ideal are eliminated from consideration before they have been fully explored. The code for doing this is shown here.

```
private def shortestPathFast(x:Int,y:Int,steps:Int):Int = {
  if(x==max && y==max) 0
  else if(x < 0 || x==maze.length || y < 0 || y==maze(x).length || maze(x)(y)<0) {
    1000000000
  } else if(maze(x)(y)>0 && maze(x)(y)<=steps) {
    1000000000
  } else {
    maze(x)(y) = steps
    drawing.refresh
    Thread.sleep(10)
    val ret = 1+(shortestPathFast(x+1,y,steps+1) min
      shortestPathFast(x-1,y,steps+1) min
      shortestPathFast(x,y+1,steps+1) min
      shortestPathFast(x,y-1,steps+1))
    ret
  }
}
```

This looks very similar to the earlier version, but there is an extra argument to the function, one extra base case, and the breadcrumbs are not picked up. The extra argument keeps track of how many steps have been taken along the current path. The breadcrumbs, instead of just marking that you have been to a square, keep track of how many steps it took to get there on the shortest path so far. The extra base case is for a room that is reached taking more steps than the current step count. In that situation, the path can not possibly be the shortest and the recursion is terminated.

If you make the maze big enough, even this approach will be insufficient. If you test an empty 30 by 30 maze you will discover this for yourself. An alternate approach is to abandon recursion completely and do a breadth-first search of the maze. By its nature, recursion is depth-first. This means that it goes as far down one path as possible before trying another path. For a shortest-path algorithm, the first solution reached is the winner. For that reason, it is more efficient to try all paths at the same time, taking one step forward on each. That approach works very well on a maze, but there are some problems for which the number of independent paths is so large that you can not keep track of all the different paths without running out of memory. The breadth-first approach also does not help with problems such as finding the longest path or counting the number of paths.

## How Many Paths Are There?

You can empirically check to see that an empty maze takes a long time to solve. With a little work we can estimate more accurately how long it would take. Imagine a 10 by 10 empty maze. In the recursive case, the function calls itself four times. Some of those will lead to base cases and immediately return. For our estimate we will say that two of the calls are not base cases. So the initial call splits to two, which split to four, and so on. After n steps in the recursion, there are roughly 2^n paths being worked on. The longest path in a 10 by 10 maze is 100 steps. To keep things simple we will stick with that number for how deep the recursion goes. It is an overestimate, but it is somewhat offset by assuming only two branches. This implies on the order of 2^100 paths.

Hopefully, it is clear that 2^100 is a very big number. Such big numbers can be hard for people to really comprehend. After all, computers are really fast. Modern computers run at clock frequencies of several gigahertz. To help us put this number into perspective, assume that your computer can do 10^9 recursive calls each second.3 We then use two other rough estimates: 2^10 ~ 10^3 and 1yr ~ 3 x 10^7 sec. This gives us the following:

```
2^100 ops ~ 10^30 ops ~ 10^21 sec ~ 3 x 10^13 yr.
```

That is a few times longer than the best estimates for the current age of the Universe.

This type of exponential growth is common for recursive algorithms. If each non-base case calls the function m times and this goes n calls deep, then there will be m^n total calls. For some problems, this seems to be unavoidable. A lot of effort goes into trying to find ways of getting around this. You should learn about approaches to dealing with this later in your studies.
