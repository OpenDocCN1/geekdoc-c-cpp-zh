
## PART III

### Case Studies

- CHAPTER 13: The World's First Sudoku “Thirty-Niner”
- CHAPTER 14: Nine Tips to Parallel-Programming Heaven
- CHAPTER 15: Parallel Track Fitting in the CERN Collider
- CHAPTER 16: Parallelizing Legacy Code

## 13

## The World's First Sudoku “Thirty-Niner”

### WHAT'S IN THIS CHAPTER?

- Lars Peters Endresen and Håvard Graff, two talented engineers from Oslo, share how they created what may be the world's first Sudoku puzzle that has 39 clues

- A hands-on exercise that mimics some of the programming techniques they used

This case study solves an intriguing problem: finding a Sudoku puzzle with 39 clues using the latest hardware advances. Multiple execution units, together with multiple cores, enable the modern programmer to tackle engineering problems that in the past would have been doable only on a supercomputer.

This case study uses the Streaming SIMD Extensions (SSE) registers and instructions in an ingenious way. The tricks used here can easily be used in other projects. The code is first optimized to run on one core, and then parallelism is introduced so that the code runs on several cores.

### THE SUDOKU OPTIMIZATION CHALLENGE

Sudoku is a number-placement puzzle that uses a 9 × 9 grid of squares into which the numbers 1 through 9 are placed. The grid is further subdivided into 3 × 3 boxes, within each of which are 3 × 3 cells. The puzzle starts with an almost empty grid with some of the cells already filled. The aim of the puzzle is to fill the grid so that every row, every column, and every 3 × 3 box contains the numbers 1 through 9. This implicitly means that no row, column, or box can have duplicated numbers within it (see Figure 13-1).

![](img/6cf231bd95f5ddb5207149d4a602ff55_411_0.png)

FIGURE 13-1: Starting and solved grids for a typical Sudoku puzzle

The challenge Endresen and Graff faced was how to generate a puzzle with 39 clues — one with 38 clues having already been produced by others. Generating Sudoku puzzles using software may seem like an easy exercise, requiring the following steps:

- 1. Write a solver using some sort of nested loop to traverse the puzzle's grid, writing logic to test that they comply with certain rules.

- 2. Write a generator that populates the puzzle with clues, using the solver to validate the puzzles being generated.

However, if you were to follow this approach, you would soon discover that the total number of puzzles that have to be processed makes the task almost impossible to achieve because of the length of time it would take to iterate through every possible solution.

### The Nature of the Challenge

More than 6 × 10²¹ different valid Sudoku boards exist. If a developer were to use brute force to try all the combinations of numbers, the programming exercise would be quite easy. However, the algorithm would require the lifetime of the programmer to complete the calculations. It has been estimated that a brute-force approach to producing a valid “thirty-niner” would take approximately 150 years to complete. This time can be reduced to something approaching a month by applying a number of strategies to produce an optimized version of the generator.

Four strategies are used to slim down the execution time:

- Use an algorithm that finds shortcuts through the brute-force approach by starting with a partially constructed board.

- Modify the code to take advantage of the enhanced execution units available in most of today's CPUs.

- Add parallelism to the code.

- Enable the generator to be dispatched across a cluster of machines.

The following sections go deeply into the first strategy. Although applied to Sudoku, these same strategies can be applied to a programmer's own complex algorithms in a similar fashion. Techniques learned here will enable programmers to produce fast, optimized code.

A number of other programming and algorithm “tricks” were used under the hood — such as checking for redundant clues — but they are not explained here because they are not important for our actual goals. The development of the code took place over a two-year period, much of it done in the developers’ spare time. Figure 13-2 shows one of the first 39-clue puzzles to be discovered and is an example of a difficult Sudoku puzzle.

A puzzle is valid only if it has one unique solution. If more than one solution exists, it cannot be classed as a Sudoku puzzle. A *minimal solution* is one where every clue is integral to the solution — that is, the puzzle has no *redundant clues*. In such a puzzle, removing any one of the clues would result in a puzzle that has more than one solution. Today, the smallest Sudoku puzzle in the world has 17 clues, and the largest puzzle has 39 clues. The race is on to find a puzzle with 40 clues.

| | | | 3 | | | | 1 |
| | 3 | 6 | | 7 | | 3 | | 1 |
| 6 | | 4 | 9 | | 1 | 3 | | 7 |
| 5 | | | | | 3 | | 2 | 4 |
| 7 | 4 | | | 6 | 2 | 5 | | 3 |
| | | 2 | | | | 5 | 7 | 1 |
| 2 | | 5 | 7 | 1 | 6 | 4 | | |
| 4 | 6 | | 2 | 9 | | 1 | 7 | 5 |
| | | | | | | | | 2 |

FIGURE 13-2: One of the first 39-clue puzzles

### The High-Level Design

The Sudoku program design that was used is made up of two components: the *generator* and the *solver*. To reduce the number of calculations required and increase the chance of success, the generator starts with an existing puzzle. One or two clues are then removed from the puzzle. New clues are then added and a brute-force iterative process is used to call the solver to determine if any valid solutions exist for the new puzzle. This process is repeated for every clue in the original puzzle.

Figure 13-3 shows how to create a new 17-clue puzzle. The generator strips two clues from an 18-clue puzzle, adds a new clue, and then uses the solver to search for any valid solutions.

![](img/6cf231bd95f5ddb5207149d4a602ff55_412_0.png)

FIGURE 13-3: The generator and solver

As shown in Figure 13-4, clues 3 and 9 in the left-hand puzzle are first removed from the first column. The generator then populates each unoccupied cell with a list of valid options (see the middle puzzle). The gray values are values where the cell can hold only one value. The solver then recursively prunes down the options to find a valid puzzle, taking care that no redundant clues exist (see the right-hand puzzle). The gray number 6 is the new clue that has been added.

![](img/6cf231bd95f5ddb5207149d4a602ff55_413_0.png)

FIGURE 13-4: Creating a 17-clue Sudoku puzzle

This method of creating a new puzzle is known as the minus-two-plus-one algorithm. A similar technique is used to find the “thirty-niner.” Taking an existing “thirty-eighter,” one clue is removed and two new clues are added — in other words, a minus-one-plus-two algorithm.

### Optimizing the Solver Using SSE Intrinsics

Modern CPUs have instructions that can work on more than one data item at the same time — that is, Single Instruction Multiple Data (SIMD) instructions. Examples of such instructions include MMX and the various Streaming SIMD Extensions (SSE, SSE2, and so forth). Because these instructions work on more than one element of data at a time, the resulting code is referred to as vectorized code. Vectorization is covered in detail in Chapter 4, “Producing Optimized Code.” Vectorized code runs much faster than code that has not been vectorized.

SSE intrinsics are compiler-generated assembler-coded functions that can be called from C/C++ code and that provide low-level access to SIMD functionality without the need to use an inline assembler. Compared to using an inline assembler, intrinsics can improve code readability, assist instruction scheduling, and help reduce the debugging effort. Intrinsics provide access to instructions that cannot be generated using the standard constructs of the C and C++ languages.

The Intel compiler supports a wide range of architectural extensions, from the early MMX instructions to the latest generation of SSE instructions. By using these SIMD instructions, it is possible to do some quite creative manipulation of the puzzle data. SSE2 (and later) supports 128-bit registers, and the individual bits of these can be used to hold all the data in a Sudoku puzzle. Note that only the first 81 bits need to be used to represent all the cells on a Sudoku board. Each bit in the 128-bit array values corresponds to a cell location. The 128-bit value at BinNum[0] records any cell containing a 1. BinNum[1] records any cell that contains a 2, and so on. Figure 13-5 gives an example of how this happens.

The following code shows how the values in Figure 13-5 would be stored in the BinNum array:

```cpp
__m128i BinNum[9];    // Declare array of 128-bit values

BinNum[0] = 0x400100;   // 1's in cells 9 and 23
BinNum[1] = 0x800000000; // 2's in cell 36
.
.
BinNum[8] = 0x80088000; // 9's in cells 16, 20 and 32
```
