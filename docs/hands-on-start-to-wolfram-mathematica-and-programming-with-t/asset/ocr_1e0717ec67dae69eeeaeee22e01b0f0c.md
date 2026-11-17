Another example is **CUDATranspose**, which has the same format as the **Transpose** command but uses a CUDA-enabled GPU to transpose a matrix.

```
CUDATranspose[ ( 0 1.1315 0 )
( 0 4.7572 0 )
( 0 5.1222 0 ) ]
```

```
{{0., 0., 0.}, {1.1315, 4.7572, 5.1222}, {0., 0., 0.}}
```

More GPU commands can be found in the documentation guide page for GPU computing.

**Clear** is used to remove all variable and function definitions from this chapter.

```
Clear[myList, dataFitApp, data1, parallelDataFitApp]
```

# Conclusion

Not all calculations in Mathematica require a parallel approach, but faster computation time can be the difference between finding an answer in minutes rather than hours. When using Mathematica for serial or parallel programs, its expansive list of commands means a wide variety of problems can be addressed fairly quickly, and sometimes converting a serial program to a parallel one is as simple as swapping in a few versions of parallel commands.

# Exercises

+   1. Use **ParallelEvaluate** to launch a computation that chooses a random integer between 1 and 25. The computation will automatically launch a subkernel for each processor core on your machine, so the number of random numbers that are returned will be dependent on your machine.

+   2. Define a variable **var25** that contains a list of five random integers between 1 and 25, and then use the appropriate command to compute **var25²** in parallel.

+   3. Using the answer from Exercise 2 as a starting point, modify the code so that each subkernel creates its own list of five random integers between 1 and 25, and then compute **var25²** in parallel.

+   4. Use **FindRoot** to locate where sin(x) + eˣ passes the x axis near a particular starting point i on the x axis. Pass this **FindRoot** command to **ParallelSubmit**, and wrap everything in a **Table** command to vary i from -3 to 3.

+   5. Use the appropriate command to evaluate all the calculations from Exercise 4 that are in a waiting state.