as well. There are also a number of applications where doing things like finding the optimal route through some type of restricted path like a maze is significant.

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

Our first task is the things that most people would probably want to do with a maze. We want to know how to get through it in the longest number of steps. To start with, we will ask the simple question of how many steps long is the shortest path. This has a significant advantage over trying to actually return a path. Not only is it a simple numeric value, it is also unique. There can be multiple paths all with the same length. That produces ambiguity if we ask for the optimal path. It also happens that having a function to find the length of the shortest path is sufficient multiple calls to this function can be used to construct the optimal path even though such a construction is less than optimal.

You can write a function to find the length of the shortest path using loops, but it is a fairly complex code. We can write a simpler solution using recursion. As with all recursive functions we can break the solution down into two broad parts, base cases and recursive cases. The base cases should be trivial to solve. There are two good base cases for the maze problem. One base case is when you reach the exit. If you are at the exit it takes zero steps to get out. Another base case is if you are checking a location which is out of the maze or in a wall. For that we want to return a value that could not possibly be a solution. We will come back to that after discussing the recursive cases.

Picture yourself standing at a location somewhere in the maze and you want to know how many steps it takes to get from your current location to the exit on the shortest path. The recursive way to do this is to imagine that you had an oracle that could tell you that answer from any of the neighboring squares and figure out how you would combine those values to determine the distance from where you are. As we said earlier in the chapter, we write a recursive function by assuming we have one that works and writing based on that assumption. Once we are done, assuming we have handled the cases properly, it will work. The oracle is our assumed working function. If you are in the maze and you can ask the oracle to tell you how many steps it takes to get out from one step to the north, south, east, and west, how would you use that information to determine the shortest distance from where you are?