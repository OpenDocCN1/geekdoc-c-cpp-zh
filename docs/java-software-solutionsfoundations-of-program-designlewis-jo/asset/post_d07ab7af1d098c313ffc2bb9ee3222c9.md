
![](img/1efaab5d34a978460f04ec9facb45c1a_614_0.png)

## SELF-REVIEW QUESTIONS (see answers in Appendix N)

- SR 12.6 Is recursion necessary?

- SR 12.7 When should recursion be avoided?

- SR 12.8 Describe what is returned by the following recursive method.

```
private static int exercise (int n)
{
   if (n < 0)
      return -1;
   else
      if (n < 10)
         return 1;
      else
         return 1 + exercise (n/10);
}
```

- SR 12.9 Write a recursive method that returns the value of 5 * n, where n > 0. See Self-Review Question 12.5. Explain why you would not normally use recursion to solve this problem.

- SR 12.10 What is indirect recursion?

## 12.3 Using Recursion

Each of the following sections describes a particular recursive problem. For each one, we examine exactly how recursion plays a role in the solution and how a base case is used to terminate the recursion. As you examine these examples, consider how complicated a non-recursive solution for each problem would be.

### Traversing a Maze

Solving a maze involves a great deal of trial and error: following a path, back-tracking when you cannot go farther, and trying other untried options. Such activities often are handled nicely using recursion. The program shown in Listing 12.1 creates a Maze object and attempts to traverse it.

### LISTING 12.1

```
//////////////////////////////////////////////////////////
// MazeSearch.java   Author: Lewis/Loftus
//
// Demonstrates recursion.
//////////////////////////////////////////////////////////
public class MazeSearch
{
   //-----------------------------------------------------------------
   //  Creates a new maze, prints its original form, attempts to
   //  solve it, and prints out its final form.
   //-----------------------------------------------------------------
   public static void main (String[] args)
   {
      Maze labyrinth = new Maze();

      System.out.println (labyrinth);

      if (labyrinth.traverse (0, 0))
         System.out.println ("The maze was successfully traversed!");
      else
         System.out.println ("There is no possible path.");

      System.out.println (labyrinth);
   }
}
```

OUTPUT

```
110110001111
1011101111001
0000101010100
1110111010111
1010000111001
1011111011111
1000000000000
1111111111111
```

The maze was successfully traversed!

```
7770110001111
3077707771001
0000707070300
7770777070333
7070000773003
7077777703333
7000000000000
7777777777777
```

The Maze class shown in Listing 12.2 uses a two-dimensional array of integers to represent the maze. The goal is to move from the top-left corner (the entry point) to the bottom-right corner (the exit point). Initially, a 1 indicates a clear path and a 0 indicates a blocked path. As the maze is solved, these array elements are changed to other values to indicate attempted paths and ultimately a successful path through the maze if one exists.

### LISTING 12.2

```
////////////////////////////////////////////////////////////////////////////
// Maze.java  Author: Lewis/Loftus
//
// Represents a maze of characters. The goal is to get from the
// top left corner to the bottom right, following a path of 1s.
////////////////////////////////////////////////////////////////////////////
public class Maze
{
   private final int TRIED = 3;
   private final int PATH = 7;
   private int[][] grid = {{1,1,1,0,1,1,0,0,0,1,1,1,1},
                           {1,0,1,1,1,0,1,1,1,1,1,0,0,1},
                           {0,0,0,0,0,1,0,1,0,1,0,1,0,0},
                           {1,1,1,0,1,1,1,1,0,1,0,1,1,1},
                           {1,0,1,0,0,0,0,1,1,1,0,0,1},
                           {1,0,1,1,1,1,1,1,1,0,1,1,1,1},
                           {1,0,0,0,0,0,0,0,0,0,0,0,0,0},
                           {1,1,1,1,1,1,1,1,1,1,1,1,1,1} };

   //
   // Attempts to recursively traverse the maze. Inserts special
   // characters indicating locations that have been tried and that
   // eventually become part of the solution.
   //

   public boolean traverse (int row, int column)
   {
       boolean done = false;

       if (valid (row, column))
       {
           grid[row][column] = TRIED; // this cell has been tried

           if (row == grid.length-1 && column == grid[0].length-1)
               done = true; // the maze is solved
           else
           {
               done = traverse (row+1, column); // down
               if (!done)
                   done = traverse (row, column+1); // right
               if (!done)
                   done = traverse (row-1, column); // up
               if (!done)
                   done = traverse (row, column-1); // left
           }

           if (done) // this location is part of the final path
               grid[row][column] = PATH;
       }

       return done;
   }

   //
   // Determines if a specific location is valid.
   //

   private boolean valid (int row, int column)
   {
       boolean result = false;

       // check if cell is in the bounds of the matrix
       if (row >= 0 && row < grid.length &&
           column >= 0 && column < grid[row].length)

       // check if cell is not blocked and not previously tried
       if (grid[row][column] == 1)
           result = true;

       return result;
   }

   //----------------------------------------------
   // Returns the maze as a string.
   //----------------------------------------------
   public String toString()
   {
       String result = "\n";
       for (int row = 0; row < grid.length; row++)
       {
           for (int column = 0; column < grid[row].length; column++)
               result += grid[row][column] + "";
           result += "\n";
       }

       return result;
   }
}
```

![](img/1efaab5d34a978460f04ec9facb45c1a_618_0.png)

The only valid moves through the maze are in the four primary directions: down, right, up, and left. No diagonal moves are allowed. In this example, the maze is 8 rows by 13 columns, although the code is designed to handle a maze of any size.

Let's think this through recursively. The maze can be traversed successfully if it can be traversed successfully from position (0, 0). Therefore, the maze can be traversed successfully if it can be traversed successfully from any positions adjacent to (0, 0), namely position (1, 0), position (0, 1), position (-1, 0), or position (0, -1). Picking a potential next step, say (1, 0), we find ourselves in the same type of situation we did before. To successfully traverse the maze from the new current position, we must successfully traverse it from an adjacent position. At any point, some of the adjacent positions may be invalid, may be blocked, or may represent a possible successful path. We continue this process recursively. If the base case, position (7, 12) is reached, the maze has been traversed successfully.

The recursive method in the Maze class is called traverse. It returns a boolean value that indicates whether a solution was found. First the method determines whether a move to the specified row and column is valid. A move is considered valid if it stays within the grid boundaries and if the grid contains a 1 in that location, indicating that a move in that direction is not blocked. The initial call to traverse passes in the upper-left location (0, 0).

If the move is valid, the grid entry is changed from a 1 to a 3, marking this location as visited so that later we don't retrace our steps. The traverse method then determines whether the maze has been completed by having reached the bottom-right location. Therefore, there are actually three possibilities of the base case for this problem that will terminate any particular recursive path:

- an invalid move because the move is out of bounds
- an invalid move because the move has been tried before
- a move that arrives at the final location

If the current location is not the bottom-right corner, we search for a solution in each of the primary directions, if necessary. First, we look down by recursively calling the traverse method and passing in the new location. The logic of the traverse method starts all over again using this new position. A solution is either ultimately found by first attempting to move down from the current location, or it's not found. If it's not found, we try moving right. If that fails, we try up. Finally, if no other direction has yielded a correct path, we try left. If no direction from the current location yields a correct solution, then there is no path from this location, and traverse returns false.

If a solution is found from the current location, the grid entry is changed to a 7. The first 7 is placed in the bottom-right corner. The next 7 is placed in the location that led to the bottom-right corner, and so on until the final 7 is placed in the upper-left corner. Therefore, when the final maze is printed, the zeros still indicate a blocked path, a 1 indicates an open path that was never tried, a 3 indicates a path that was tried but failed to yield a correct solution, and a 7 indicates a part of the final solution of the maze.

Note that there are several opportunities for recursion in each call to the traverse method. Any or all of them might be followed, depending on the maze configuration. Although there may be many paths through the maze, the recursion terminates when a path is found. Carefully trace the execution of this code while following the maze array to see how the recursion solves the problem. Then consider the difficulty of producing a non-recursive solution.
