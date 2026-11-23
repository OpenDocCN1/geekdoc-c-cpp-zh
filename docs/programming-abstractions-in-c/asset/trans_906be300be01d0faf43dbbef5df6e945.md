

## 迷宫求解算法的编码

Although the recursive insight and the simple cases are all you need to solve the problem on a conceptual level, writing a complete program to navigate a maze requires you to consider a number of implementation details as well. For example, you need to decide on a representation for the maze itself that allows you to figure out where the walls are, keep track of the current position, indicate that a particular square is marked, and determine whether you have escaped from the maze. While designing an appropriate data structure for the maze is an interesting programming challenge in its own right, it has very little to do with understanding the recursive algorithm, which is the focus of this discussion. If anything, the details of the data structure are likely to get in the way and make it more difficult for you to understand the algorithmic strategy as a whole. Fortunately, it is possible to set those details aside by introducing a new interface that hides some of the complexity. The `maze.h` interface in Figure 9-2 exports a class called `Maze` that encapsulates all the information necessary to keep track of the passages in a maze and to display that maze in the graphics window.

Once you have access to the `Maze` class, writing a program to solve a maze becomes much simpler. The goal of this exercise is to write a function

```cpp
bool solveMaze(Maze & maze, Point pt) ;
```

The arguments to `solveMaze` are (1) the `Maze` object that holds the data structure and (2) the starting position, which changes for each of the recursive subproblems. To ensure that the recursion can terminate when a solution is found, the `solveMaze` function returns `true` if a solution has been found, and `false` otherwise.

Given this definition of `solveMaze`, the main program looks like this:

```cpp
int main() {
    initGraphics();
    Maze maze("SampleMaze.txt");
    maze.showInGraphicsWindow();
    if (solveMaze(maze, maze.getStartPosition())) {
        cout << "The marked path is a solution." << endl;
    } else {
        cout << "No solution exists." << endl;
    }
    return 0;
}
```

## 图 9-2 maze.h 接口

```cpp
/*
 * File: maze.h
 *
 * This interface exports the Maze class.
 *
#ifndef _maze_h
#define _maze_h

#include "grid.h"
#include "point.h"

/*
 * Class: Maze
 * ------------
 * This class represents a two-dimensional maze contained in a rectangular
 * grid of squares.  The maze is read in from a data file in which the
 * characters '+', '-', and '|' represent corners, horizontal walls, and
 * vertical walls, respectively, spaces represent open passageway squares.
 * The starting position is indicated by the character 'S'.  For example,
 * the following data file defines a simple maze:
 *
 * +-+-+-+-+-+
 * |         |
 * +-+ +-+ +-+
 * | |   |   |
 * +-+-+-+-+-+
 */

class Maze {

public:

/*
 * Constructor: Maze
 * Usage: Maze maze(filename);
 * --------------------------
 * Constructs a new maze by reading the specified data file.
 */
Maze(string filename);

/*
 * Method: showInGraphicsWindow
 * Usage: showInGraphicsWindow();
 *        showInGraphicsWindow(x, y);
 * --------------------------------
 * Displays the maze in the graphics window, positioned with its origin
 * at the point (x, y), which defaults to center the maze in the window.
 */
void showInGraphicsWindow();
void showInGraphicsWindow(double x, double y);
```

## 图 9-2 maze.h 接口（续）

```cpp
/* Method: getStartPosition
 * Usage: Point start = maze.getStartPosition();
 * ----------------------------------------------------------
 * Returns a Point indicating the coordinates of the start square.
 */
Point getStartPosition();

/* Method: isOutside
 * Usage: if (maze.isOutside(pt)) . . .
 * ----------------------------------------------------------
 * Returns true if the specified point is outside the boundary of the maze.
 */
bool isOutside(Point pt);

/* Method: wallExists
 * Usage: if (maze.wallExists(pt, dir)) . . .
 * ----------------------------------------------------------
 * Returns true if there is a wall in direction dir from the square at pt.
 */
bool wallExists(Point pt, Direction dir);

/* Method: markSquare
 * Usage: maze.markSquare(pt);
 * ----------------------------------------------------------
 * Marks the specified square in the maze.
 */
void markSquare(Point pt);

/* Method: unmarkSquare
 * Usage: maze.unmarkSquare(pt);
 * ----------------------------------------------------------
 * Unmarks the specified square in the maze.
 */
void unmarkSquare(Point pt);

/* Method: isMarked
 * Usage: if (maze.isMarked(pt)) . . .
 * ----------------------------------------------------------
 * Returns true if the specified square is marked.
 */
bool isMarked(Point pt);
#include "mazepriv.h"
};
```

The code for the `solveMaze` function appears in Figure 9-3, along with the function `adjacentPoint(start, dir)`, which returns the point you reach if you move in the specified direction from the starting point.

## 图 9-3 `solveMaze` 函数的实现

```cpp
/*
 * Function: solveMaze
 * Usage: solveMaze(maze, start);
 * ------------------------------------------------------------
 * Attempts to generate a solution to the current maze from the specified
 * start point. The solveMaze function returns true if the maze has a
 * solution and false otherwise. The implementation uses recursion
 * to solve the submazes that result from marking the current square
 * and moving one step along each open passage.
 */
bool solveMaze(Maze & maze, Point start) {
   if (maze.isOutside(start)) return true;
   if (maze.isMarked(start)) return false;
   maze.markSquare(start);
   for (Direction dir = NORTH; dir <= WEST; dir++) {
      if (!maze.wallExists(start, dir)) {
         if (solveMaze(maze, adjacentPoint(start, dir))) {
            return true;
         }
      }
   }
   maze.unmarkSquare(start);
   return false;
}

/*
 * Function: adjacentPoint
 * Usage: Point finish = adjacentPoint(start, dir);
 * ------------------------------------------------------------
 * Returns the point that results from moving one square from start
 * in the direction specified by dir. For example, if pt is the
 * point (1, 1), calling adjacentPoint(pt, EAST) returns the
 * point (2, 1). To maintain consistency with the graphics package,
 * the y coordinates increase as you move downward on the screen. Thus,
 * moving NORTH decreases the y component, and moving SOUTH increases it.
 */
Point adjacentPoint(Point start, Direction dir) {
   switch (dir) {
   case NORTH: return Point(start.getX(), start.getY() - 1);
   case EAST: return Point(start.getX() + 1, start.getY());
   case SOUTH: return Point(start.getX(), start.getY() + 1);
   case WEST: return Point(start.getX() - 1, start.getY());
   }
   return start;
}
```

## 让自己相信解法有效

In order to use recursion effectively, at some point you must be able to look at a recursive function like the `solveMaze` example in Figure 9-3 and say to yourself something like this: “I understand how this works. The problem is getting simpler because more squares are marked each time. The simple cases are clearly correct. This code must do the job.” For most of you, however, that confidence in the power of recursion will not come easily. Your natural skepticism makes you want to see the steps in the solution. The problem is that, even for a maze as simple as the one shown earlier in this chapter, the complete history of the steps involved in the solution is far too large to think about comfortably. Solving that maze, for example, requires 66 calls to `solveMaze` that are nested 27 levels deep when the solution is finally discovered. If you attempt to trace the code in detail, you will almost certainly get lost.

If you are not yet ready to accept the recursive leap of faith, the best you can do is track the operation of the code in a more general sense. You know that the code first tries to solve the maze by moving one square to the north, because the `for` loop goes through the directions in the order defined by the `Direction` enumeration. Thus, the first step in the solution process is to make a recursive call that starts in the following position:

![](img/0b1a45d6f24e03accf8c3b950de16661_411_0.png)

At this point, the same process occurs again. The program again tries to move north and makes a new recursive call in the following position:

![](img/0b1a45d6f24e03accf8c3b950de16661_411_1.png)

