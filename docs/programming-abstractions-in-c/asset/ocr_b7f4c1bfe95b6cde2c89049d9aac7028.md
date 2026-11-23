10. In the game of Minesweeper, a player searches for hidden mines on a rectangular grid that might—for a very small board—look like this:

![](bbox=[0.34, 0.175, 0.52, 0.31])

One way to represent that grid in C++ is to use a grid of Boolean values marking mine locations, where `true` indicates the location of a mine. In Boolean form, this sample grid therefore looks like this:

![](bbox=[0.34, 0.39, 0.52, 0.53])

Given such a grid of mine locations, write a function

```
void fixCounts(Grid<bool> & mines, Grid<int> & counts);
```

that creates a grid of integers storing the number of mines in each neighborhood. The neighborhood of a location includes the location itself and the eight adjacent locations, but only if they are inside the boundaries of the grid. The reference parameter `counts` is used to store the result. Your job in this exercise is to make sure that it has the same size as the `mines` grid and then to assign to each element an integer between 0 and 9. For example, if `mineLocations` contains the Boolean grid shown earlier, the code

```
Grid<int> mineCounts;
fixCounts(mineLocations, mineCounts);
```

should initialize `mineCounts` as follows: