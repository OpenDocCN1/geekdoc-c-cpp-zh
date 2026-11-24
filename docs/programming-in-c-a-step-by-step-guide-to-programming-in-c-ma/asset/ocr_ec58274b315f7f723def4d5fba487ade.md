```
{
if(n=0)
return(1);
else
return (n*fact(n-1));
}
```

Please execute this program and observe the result.

# **Example 5.4: The Towers of Hanoi.**

The Towers of Hanoi is a game played with three poles and a number of different sized disks. Each disk has a hole in the center, allowing it to be stacked around any of the poles. Initially, the disks are stacked on the leftmost pole in the order of decreasing size, i.e, the largest on the bottom, and the smallest on the top as illustrated in Figure 5.1.

![](bbox=[0.04, 0.54, 0.4, 0.76])

Figure 5.1: Illustration for Tower of Hanoi

The aim of the game is to transfer the disks from the leftmost pole to the rightmost pole, without ever placing a larger disk on top of a smaller disk. Only one disk may be moved at a time, and each disk must always be placed around one of the poles.