+   3.2.1 Example: Mutual Outlinks Problem . . . . . 38

+   3.3 A Note on Code Complexity . . . . . . . . . . 40

+   3.4 Example: All Possible Regressions . . . . . . . 41

+   3.4.1 Parallelization Strategies . . . . . . . . . 41

+   3.4.2 The Code . . . . . . . . . . . . . . . . . 42

+   3.4.3 Sample Run . . . . . . . . . . . . . . . . 45

+   3.4.4 Code Analysis . . . . . . . . . . . . . . . 45

+   3.4.4.1 Our Task List . . . . . . . . . . . . . . 46

+   3.4.4.2 Chunking . . . . . . . . . . . . . . . . 47

+   3.4.4.3 Task Scheduling . . . . . . . . . . . . . 47

+   3.4.4.4 The Actual Dispatching of Work . . . . . . 48

+   3.4.4.5 Wrapping Up . . . . . . . . . . . . . . . 50

+   3.4.5 Timing Experiments . . . . . . . . . . . . 50

+   3.5 The partools Package . . . . . . . . . . . . 52

+   3.6 Example: All Possible Regressions, Improved Version . . 52

+   3.6.1 Code . . . . . . . . . . . . . . . . . . . 53

+   3.6.2 Code Analysis . . . . . . . . . . . . . . . 56

+   3.6.3 Timings . . . . . . . . . . . . . . . . . 56

+   3.7 Introducing Another Tool: multicore . . . . . . 57

+   3.7.1 Source of the Performance Advantage . . . . . 58

+   3.7.2 Example: All Possible Regressions, Using multicore . 59

+   3.8 Issues with Chunk Size . . . . . . . . . . . . 63

+   3.9 Example: Parallel Distance Computation . . . . . 64

+   3.9.1 The Code . . . . . . . . . . . . . . . . . 65

+   3.9.2 Timings . . . . . . . . . . . . . . . . . 68

+   3.10 The foreach Package . . . . . . . . . . . . 69

+   3.10.1 Example: Mutual Outlinks Problem . . . . . . 70