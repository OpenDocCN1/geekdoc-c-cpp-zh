The knight makes only L-shaped moves (two spaces in one direction and one in a perpendicular direction). Thus, as shown in Fig. 8.28, from a square near the middle of an empty chessboard, the knight (labeled K) can make eight different moves (numbered 0 through 7).

+   a) Draw an eight-by-eight chessboard on a sheet of paper, and attempt a Knight's Tour by hand. Put a 1 in the starting square, a 2 in the second square, a 3 in the third and so on. Before starting the tour, estimate how far you think you'll get, remembering that a full tour consists of 64 moves. How far did you get? Was this close to your estimate?

+   b) Now let's develop an app that will move the knight around a chessboard. The board is represented by an eight-by-eight rectangular array board. Each square is initialized to zero. We describe each of the eight possible moves in terms of their horizontal and vertical components. For example, a move of type 0, as shown in Fig. 8.28, consists of moving two squares horizontally to the right and one square vertically upward. A move of type 2 consists of moving one square horizontally to the left and two squares vertically upward. Horizontal moves to the left and vertically upward moves are indicated with negative numbers. The eight moves may be described by two one-dimensional arrays, horizontal and vertical, as follows:

![](bbox=[0.14, 0.38, 0.85, 0.6])

```
horizontal[ 0 ] = 2   vertical[ 0 ] = -1
horizontal[ 1 ] = 1   vertical[ 1 ] = -2
horizontal[ 2 ] = -1  vertical[ 2 ] = -2
horizontal[ 3 ] = -2  vertical[ 3 ] = -1
horizontal[ 4 ] = -2  vertical[ 4 ] = 1
horizontal[ 5 ] = -1  vertical[ 5 ] = 2
horizontal[ 6 ] = 1   vertical[ 6 ] = 2
horizontal[ 7 ] = 2   vertical[ 7 ] = 1
```

Let variables currentRow and currentColumn indicate the row and column, respectively, of the knight's current position. To make a move of type moveNumber, where moveNumber is between 0 and 7, your app should use the statements

```
currentRow += vertical[ moveNumber ];
currentColumn += horizontal[ moveNumber ];
```

Write an app to move the knight around the chessboard. Keep a counter that varies from 1 to 64. Record the latest count in each square the knight moves to. Test each potential move to see if the knight has already visited that square. Test every potential move to ensure that the knight does not land off the chessboard. Run the app. How many moves did the knight make?