# 7.13 If Statement Example: Will one box fit in another?

# The Problem

The problem is as follows: given the dimensions of one box W1xL1xH1, does there exist a way to rotate it so that it will fit inside of a second box with dimensions W2xL2xH2.

At first you may think that the ideal solution would be to just check the three following conditions:

+   (1) W1 <= W2
+   (2) L1 <= L2
+   (3) H1 <= H2

but you quickly realize that this only accounts for one possible orientation of the first box and another one may work.

After some thought, it becomes clear that we need to compare the smallest dimensions of both boxes, the second smallest and the largest. In essence, we need to sort the three dimensions first, and then we can do the comparison. We will declare six new variables to store the sorted information (instead of changing the original length, width and height of the given boxes.).

Though this is easy to do by hand, it will quickly be apparent that this task (sorting two sets of three values and then comparing the three pairs of values) is rather tedious. Later in the book we will be introduced to arrays and functions, which will make this easier.

# A Helpful Segment of Code

First, let's look at a segment of code that will take care of this sorting problem, and then we'll look at the whole program that solves this problem:

```
int W, L, H;
// Assume these values get initialized here.
// int small, middle, big;

// Assign small.
small = H; // Pick a default and change it if necessary.
if (W < L && W < H)
    small = W;
```