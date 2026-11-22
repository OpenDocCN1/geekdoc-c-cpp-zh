For example, the last list element says that one of the combinations is (3,4), corresponding to the model with predictors 3 and 4, i.e., columns 3 and 4 of x.

Thus, the list allcombs is our task list, one task per element of the list.

As mentioned, the basic idea is simple: We distribute these tasks, 10 of them in this case, to the workers. Each worker then runs regressions on each of its assigned combinations, and returns the results to the manager, which coalesces them.

# 3.4.4.2 Chunking

Here we set up chunking, with the line

```
tasks <- seq(1, ncombs, chunksize)
```

In the above example, tasks will be (1,3,5,7,9). Our code will interpret these numbers as the starting indices of the various chunks, with for example 3 meaning the chunk starting at the third combination, i.e., the third element of allcombs. Since our chunk size is 2 in this example, the chunk will consist of the third and fourth combinations in allcombs: This chunk will consist of two single-predictor models, one using predictor 3 and the other using predictor 4.

# 3.4.4.3 Task Scheduling

Let us name our two workers P1 and P2, and suppose we use static scheduling, the default for snow. The package implements scheduling in a Round Robin manner. Recalling that our vector tasks is (1,3,5,7,9), we see that 1 will be assigned to P1, 3 will be assigned to P2, 5 will be assigned to P1, and so on. Again, note that assigning 3 to P2, for instance, means that combinations 3 and 4 will be handled by that worker, since our chunk size is 2.

In our call to snowpar(), we would set chunksize to 2 and set dyn to FALSE, as we are using static scheduling. We are not reversing the order of tasks, so we set rvrs to FALSE.

In the dynamic case, at first the assignment will match the static case, with P1 getting combinations 1 and 2, and P2 being assigned 3 and 4. After that, though, things are unpredictable. The manager could assign combinations 5 and 6 to either P1 or P2, depending on which worker finishes its initial