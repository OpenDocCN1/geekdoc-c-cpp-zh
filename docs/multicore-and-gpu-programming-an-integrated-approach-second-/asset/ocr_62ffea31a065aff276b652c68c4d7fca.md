```
// main (int argc, char *argv[])
{
    // build a sample tree
    Node <int >*head =
    ...
    #pragma omp parallel
    {
    #pragma omp single
    {
        postOrder (head);
    }
    }
    return 0;
}
```

The parallel pragma of line 43 sets up the multi-threaded execution of the structured block that follows. Although the single directive limits to one the calls to the postOrder() function, this in turn creates two new tasks to handle the two children of a node (via the task directives on lines 27 and 29). The recursive nature of the postOrder() function means that we eventually get one task for every node in the tree. As discussed earlier, we can limit the “explosion” of task creation by using the if or final clauses in the task directives, but this is not the essence of our example.

In order to force a postorder traversal, the tasks associated with the children of a node must be complete prior to processing the node itself via the call of line 33. The taskwait directive of line 31 ensures just that, by blocking the execution of the current task running the postOrder() function, until all the child tasks it spawned are complete.

+   ordered: Is used inside a parallel for region to enforce the sequential execution of the structured block it heads. So while the iterations of a for loop may be partitioned according to the schedule clause and assigned to different threads to execute out-of-order, the ordered block has to execute as if it was done sequentially. The consequence is that if two threads are assigned successive groups of loop iterations, the second thread will have to block at the entry of its ordered block, until the first thread completes its own ordered block(s).

Any type of schedule can be used in a parallel for that contains an ordered directive. The only restriction is that the parallel for must have an ordered clause specified. However, if the ordered block is executed in every iteration, a static or dynamic schedule with a chunk size of 1 should maximize the concurrency potential. On the other hand, a guided schedule will result in a mostly sequential execution.

It should be noted that the ordered directive does not have to be lexically included in a parallel for. It can just as well be in a function that is called by the loop. The ordered clause should still be included in the for pragma. A for directive with an