That's it! You're finished. You've reduced the problem of moving a tower of size eight to one of moving a tower of size seven. More importantly, this recursive strategy generalizes to towers of size N as follows:

+   1. Move the top N-1 disks from the start spire to the temporary spire.
+   2. Move a single disk from the start spire to the finish spire.
+   3. Move the stack of N-1 disks from the temporary spire back to the finish spire.

At this point, it is hard to avoid saying to yourself, “Okay, I can reduce the problem of moving a tower of size N-1, but how do I accomplish that?” The answer, of course, is that you move a tower of size N-1 in precisely the same way. You break that problem down into one that requires moving a tower of size N-2, which further breaks down into moving a tower of size N-3, and so forth, until there is just one disk to move. Psychologically, however, the important thing is to avoid asking that question altogether. The recursive leap of faith should be sufficient. You’ve reduced the scale of the problem without changing its form. That’s the hard work. All the rest is bookkeeping, and it’s best to let the computer take care of that.

Once you have identified the simple cases and the recursive decomposition, all you need to do is plug them into the standard recursive paradigm, which results in the following pseudocode procedure:

```
void moveTower(int n, char start, char finish, char tmp) {
   if (n == 1) {
      Move a single disk from start to finish.
   } else {
      Move a tower of size n - 1 from start to tmp.
      Move a single disk from start to finish.
      Move a tower of size n - 1 from tmp to finish.
   }
}
```

# Validating the strategy

Although the pseudocode strategy is in fact correct, the derivation up to this point has been a little careless. Whenever you use recursion to decompose a problem, you must make sure that the new problems are identical in form to the original. The task of moving N-1 disks from one spire to another certainly sounds like an instance of the same problem and fits the moveTower prototype. Even so, there is a subtle but important difference. In the original problem, the destination and temporary spires are empty. When you move a tower of size N-1 to the temporary spire as part of the recursive strategy, you’ve left a disk behind on the starting spire. Does the presence of that disk change the nature of the problem and thus invalidate the recursive solution?