
```
Thread.sleep(100)
}
def moveDisk(from:Int,to:Int) {
 require(pegs(to).isEmpty || pegs(from).head < pegs(to).head)
 pegs(to) = pegs(from).head :: pegs(to)
 pegs(from) = pegs(from).tail
 renderPegs
}
```

```
def moveNDisks(n:Int,from:Int,to:Int) {
 val other = 3-from-to
 if(n==1) {
 moveDisk(from, to)
 } else {
 moveNDisks(n-1, from, other)
 moveDisk(from, to)
 moveNDisks(n-1, other, to)
 }
}
```

```
val frame=new MainFrame {
 title="Hanoi"
 contents=panel
 resizable=false
}
```

```
frame.visible=true

moveNDisks(pegs(0).size, 0, 2)

println(pegs.map(a => a.mkString(" ")).mkString("\n"))
```

If you play with this code a bit you will notice that tall stacks of disks take a very long time to move. This leads to the question of just how many moves does it take to get N disks from one peg to another? The recursive code makes this question fairly easy to answer if we are happy with a recursive function for the answer.

```
f(N) =
 1       N = 1
 1 + 2 * f(N - 1)  otherwise
```

This can be simplified to f(N) = 2^N - 1. So the number of moves grows exponentially in the number of disks. Stacks of 20 or 30 disks would indeed take a very long time to complete.

## 15.5 Mazes

Another class of problems that calls for recursion is those involving mazes. This might also seem to be more for recreation, but mazes are a simplified case of something called graphs which are very important in Computer Science and are used to represent all types of different problems. The same approaches that we will use here for mazes apply to graphs as well. There are also a number of applications where doing things like finding the optimal route through some type of restricted path like a maze is significant.

To keep things simple, we are going to use a rather basic approach to building our mazes. Instead of having a grid with walls between cells, we will have a grid where complete squares can either be open or be occupied by a wall. This representation means that we can use a 2-D Array of values that tell us if there is a wall or not. In theory we could use an Array[Array[Boolean]] for this purpose, but in practice we will have use of being able to put numeric values in the "rooms" so an Array[Array[Int]] will be more practical.

We will define the maze with code like the following.

```
val maze=Array(Array( 0, 0, 0, 0, 0, 0, 0, 0, 0, 0),
           Array(-1,-1,-1, 0,-1,-1,-1,-1,-1,-1,-1, 0),
           Array( 0, 0, 0, 0,-1, 0, 0, 0, 0,-1, 0),
           Array( 0,-1, 0,-1,-1,-1,-1,-1, 0, 0, 0),
           Array( 0,-1, 0,-1, 0, 0,-1,-1,-1,-1, 0),
           Array( 0,-1,-1,-1,-1, 0, 0, 0, 0, 0, 0),
           Array( 0,-1, 0, 0,-1, 0,-1,-1,-1,-1, 0),
           Array( 0, 0, 0,-1,-1, 0,-1, 0, 0, 0, 0),
           Array( 0,-1, 0,-1,-1, 0,-1,-1,-1,-1, 0),
           Array( 0,-1, 0, 0, 0, 0,-1, 0, 0, 0, 0))
```

This builds a 2-D Array of Ints that uses a 0 to represent an open square and a -1 to represent a wall. The use of -1 for a wall is intentional so that positive numbers can be used to represent other things later. This particular maze is only 10x10 in size. This is a good size to start off with for our purposes though it does not allow for a very complex maze.

Our first task is the things that most people would probably want to do with a maze. We want to know how to get through it in the longest number of steps. To start with, we will ask the simple question of how many steps long is the shortest path. This has a significant advantage over trying to actually return a path. Not only is it a simple numeric value, it is also unique. There can be multiple paths all with the same length. That produces ambiguity if we ask for the optimal path. It also happens that having a function to find the length of the shortest path is sufficient. Multiple calls to this function can be used to construct the optimal path even though such a construction is less than optimal.

You can write a function to find the length of the shortest path using loops, but it is a fairly complex code. We can write a simpler solution using recursion. As with all recursive functions we can break the solution down into two broad parts, base cases and recursive cases. The base cases should be trivial to solve. There are two good base cases for the maze problem. One base case is when you reach the exit. If you are at the exit it takes zero steps to get out. Another base case is if you are checking a location which is out of the maze or in a wall. For that we want to return a value that could not possibly be a solution. We will come back to that after discussing the recursive cases.

Picture yourself standing at a location somewhere in the maze and you want to know how many steps it takes to get from your current location to the exit on the shortest path. The recursive way to do this is to imagine that you had an oracle that could tell you that answer from any of the neighboring squares and figure out how you would combine those values to determine the distance from where you are. As we said earlier in the chapter, we write a recursive function by assuming we have one that works and writing based on that assumption. Once we are done, assuming we have handled the cases properly, it will work. The oracle is our assumed working function. If you are in the maze and you can ask the oracle to tell you how many steps it takes to get out from one step to the north, south, east, and west, how would you use that information to determine the shortest distance from where you are?

To make this more concrete, picture yourself at a four-way intersection. You ask the oracle about each direction and get values of 7, 13, 4, and 19. So the shortest path lies in the direction that gave you back 4. However, that was the distance from one step in that direction. The minimum distance from where you are is one greater than that, or 5 steps. It is the minimum of the four, plus one step to get to that other location. The solution of taking the minimum also points us in the proper direction for the base case of hitting a wall or going out of bounds. If the best solution is the minimum, we should return a number that can not possibly be the minimum for a bad path. A large number such as one billion will suffice for virtually any maze. You might be tempted to use `Int.MaxValue`, but remember that we are adding 1 to it. Try doing `Int.MaxValue+1` in the REPL and you will see why that is not an ideal choice.

That defines our recursive case. There is only one other factor that needs to be considered. If you have ever been in a hedge maze or some other maze where you can not see over the walls, it can be quite difficult to tell one location from another, and unless you do something to mark your previous locations you can wind up running in circles and never finding your way out. A rather famous solution to this problem was described by the Brothers Grimm in Hansel and Gretel who left breadcrumbs to mark their path. We will choose the same approach. Assuming you have no birds in your computer this should work better for you than it did for the children. If you do have birds in your computer, you should probably deal with that before reading on.

So the last facet that we need for our algorithm is the ability to drop down breadcrumbs to mark our path. If we ever come back upon our breadcrumbs we will treat it just like being in a wall or out of bounds. We will also sweep up our breadcrumbs before we return from a path. This was not required by Hansel and Gretel who simply wanted to be able to find their path. We, however, want to find an optimal path and leaving breadcrumbs all over the place would often cause us to miss such a path. Converting this all to code produces the following.

```
def shortestPath(maze:Array[Array[Int]], x:Int, y:Int, endX:Int, endY:Int):Int = {
if(x < 0 || y < 0 || y >= maze.length || x >= maze(y).length || maze(y)(x) != 0) {
1000000000
} else if(x == endX && y == endY) {
0
} else {
maze(y)(x) = 1
val dist = (shortestPath(maze, x + 1, y, endX, endY) min
shortestPath(maze, x - 1, y, endX, endY) min
shortestPath(maze, x, y + 1, endX, endY) min
shortestPath(maze, x, y - 1, endX, endY)) + 1
maze(y)(x) = 0
dist
}
}
```

The whole function is built from `if` expressions. The first option is for going out of bounds, hitting a wall, or coming across one of our breadcrumbs, and it returns one billion, a number so large it can not possibly be a valid path, but one small enough that we also will not overflow it by adding 1 for other steps through the maze. The second case is where we have reached the end. These two can be reversed and would need to be if the exit were outside of the bounds or marked by a special value in the array. The last case in the recursive case which drops a breadcrumb, makes four recursive calls and combines them with `min`, then picks up the breadcrumb and returns. This code could be invoked with this call.
