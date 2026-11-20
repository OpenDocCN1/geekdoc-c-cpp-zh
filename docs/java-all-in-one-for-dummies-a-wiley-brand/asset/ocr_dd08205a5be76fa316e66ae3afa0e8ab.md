As you can see, the program indicates that the knight's legal moves from e4 are c5, d6, f6, g5, g3, f2, d2, and c3. Also, the graphic representation of the board indicates where the knight is and where he can go.

# Listing 2-2: Playing Chess in a For Dummies Book

```
import java.util.Scanner;

public class KnightMoves
{
    static Scanner sc = new Scanner(System.in);

    // the following static array represents the 8
    // possible moves a knight can make
    // this is an 8 x 2 array
    static int[][] moves = { {-2, -1},
                             {-1, -2},
                             { 1, -2},
                             { 2, -1},
                             { 2, 1},
                             { 1, 2},
                             {-1, 2},
                             {-2, 1} };

    public static void main(String[] args)
    {
        System.out.printIn("Welcome to the "
                           + "Knight Move calculator: \n");
        do
        {
            showKnightMoves();
        }
        while (getYorN("Do it again?"));
    }

    public static void showKnightMoves()
    {
        // The first dimension is the file (a, b, c, etc.)
        // The second dimension is the rank (1, 2, 3, etc.)
        // Thus, board[2][4] is c5.
        // A value of 0 means the square is empty
        // 1 means a knight is in the square
        // 2 means the knight could move to the square
        int[][] board = new int[8][8];

        String kSquare; // the knight's position as a Pos
        Pos kPos; // the knight's position as a Pos

        // get the knight's initial position
        do
        {
            System.out.print("Enter knight's position: ");
            kSquare = sc.nextLine();
            kPos = convertSquareToPos(kSquare);
        } while (kPos == null);

        board[kPos.x][kPos.y] = 1;

        System.out.printIn("At the knight is at square "
                           + kSquare + " (" + kPos + ")");
        System.out.printIn();
        System.out.printIn("From here the knight can move to:");
```