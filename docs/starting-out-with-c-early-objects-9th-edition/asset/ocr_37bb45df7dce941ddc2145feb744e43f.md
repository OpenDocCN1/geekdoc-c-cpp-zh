Move a disk from peg 1 to peg 3.
Move n - 1 disks from peg 2 to peg 3, using peg 1 as a temporary peg.
End If

We will now write a function that implements this solution by printing a sequence of moves that solves the game. We will also use names rather than numbers to describe the pegs. The object of the function is then to move a stack of disks from a source peg (peg 1) to a destination peg (peg 2) using a temporary peg (peg 3). Here is the code for the function:

```
void moveDisks(int n, string source, string dest, string temp)
{
   if (n > 0)
   {
      // Move n - 1 disks from source to temp
      // using dest as the temporary peg
      moveDisks(n - 1, source, temp, dest);

      // Move a disk from source to dest
      cout << "Move a disk from " << source
           << " to " << dest << endl;

      // Move n - 1 disks from temp to dest
      // using source as the temporary peg
      moveDisks(n - 1, temp, dest, source);
   }
}
```

The base case occurs when n = 0 and there are no disks to be moved. In this case, the function call returns without doing anything. The function is demonstrated in Program 14-9 .

# Program 14-9

```
1 // This program displays a solution to the Towers of
2 // Hanoi game.
3
4 #include <iostream>
5 using namespace std;
6
7 // Function prototype
8 void moveDisks(int, string, string, string);
9
10 int main()
11 {
12    // Play the game with 3 disks
13    moveDisks(3, "peg 1", "peg 3", "peg 2");
14    cout << "All the disks have been moved!"
15
16    return 0;
17 }
```