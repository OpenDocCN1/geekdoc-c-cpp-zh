from Reactor directly. Indeed, this is what the author did originally. However, that breaks serialization as the Reactor type includes a link to non-serializable data. The code was reworked with the newly created Clickable trait to fix serialization, and it had the added benefit of allowing the transformation code to be consolidated. The full Event is passed through to the react method to allow matching as well as to provide screen coordinates in case those are desired.

Inside of the DrawMaze class, the react method uses integer division to find the block that was clicked, then uses a function variable called clickAction to determine what happens on a click. The value of clickAction is set when the user selects a radio button from the properties panel. This approach abstracts the behavior away from the react method and puts it directly into the radio button code so that the names shown to the user and the code for the behaviors are adjacent. Note that the path finding calls Actor.actor to run in a separate thread because those actions can take a significant amount of time, and we want the event handling thread free to repaint for the animations.

# 28.2.3 Optimizing the Maze

If you played around with the maze some back in chapter 15 or with this code here, you might have noticed something. If you keep taking out wall after wall and run the shortest path function, as you remove walls, the function will start to run more and more slowly. At a certain point, you will make the maze empty enough that the function will take longer than you have the patience to let it run. This happens because the basic algorithm tests all possible paths to find the shortest. The number of possible paths is extremely large for an empty maze. The DrawMaze allows you to change the size as well. A 10 by 10 maze is sufficient to take many times longer than a human life if left empty, going to 20 by 20 or larger makes things far worse.

There are ways around this. The way we will discuss here makes the breadcrumbs smarter so that they can provide additional information so that paths which have no chance of being ideal are eliminated from consideration before they have been fully explored. The code for doing this is shown here.

```
private def shortestPathFast(x:Int,y:Int,steps:Int):Int = {
  if(x==max && y==max) 0
  else if(x <| | x==maze.length || y <| | y==maze(x).length || maze(x)(y)<0) {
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

This looks very similar to the earlier version, but there is an extra argument to the function, one extra base case, and the breadcrumbs are not picked up. The extra argument keeps track of how many steps have been taken along the current path. The breadcrumbs, instead of just marking that you have been to a square, keep track of how many steps it took to get