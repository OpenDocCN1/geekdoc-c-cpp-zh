we can (recursively) move n - 1 disks from peg 1 to peg 2 while using peg 3 as the temporary peg, then the largest disk will be left sitting on peg 1. We can then move this disk to peg 3, then move peg 2 to peg 3 in one step (recursively), move the n - 1 disks from peg 2 to peg 3. This time using peg 1 as the temporary disk. This can be formulated in pseudocode as follows.

To move n disks from peg 1 to peg 3, using peg 2 as temporary disk as follows:

+   If n > 1 Then Move n - 1 disks from peg 1 to peg 2, using peg 3 as temporary peg. Move a disk from peg 1 to peg 3. Move n - 1 disk from peg 2 to peg 3, using peg 1 as a temporary peg. End If

We will now write a function that implements this solution by printing a sequence of moves that solves the game. We will also use names for the pegs, instead of numbers, to make the output of the function easier to understand. The function takes a stack of disks from a source peg (peg 1) to a destination peg (peg 2) using a temporary peg (peg 3). Here is the code for the function:

```
void hanoi(int n, int source, int dest, int temp)
{
    if (n > 0)
    {
        // Move n - 1 disks from source to temp
        // (using dest as the temporary peg)
        hanoi(n - 1, source, temp, dest);
        // Move disk from source to dest
        cout << "Move a disk from " << source << " to " << dest << endl;
        // Move n - 1 disks from temp to dest
        // (using source as the temporary peg)
        hanoi(n - 1, temp, dest, source);
    }
}
```

The base case occurs when n = 0 and there are no disks to be moved. In this case the function call returns without doing anything. The function is demonstrated in Program 14-9.