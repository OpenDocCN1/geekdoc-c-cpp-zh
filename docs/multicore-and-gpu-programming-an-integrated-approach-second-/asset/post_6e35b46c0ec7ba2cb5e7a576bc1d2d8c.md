
// main(int argc, char *argv[])
{
    // build a sample tree
    Node<int>* head =
    ...
    #pragma omp parallel
    {
    #pragma omp single
    {
        postOrder(head);
    }
    }
    return 0;
}

The parallel pragma of line 43 sets up the multi-threaded execution of the structured block that follows. Although the single directive limits to one the calls to the postOrder() function, this in turn creates two new tasks to handle the two children of a node (via the task directives on lines 27 and 29). The recursive nature of the postOrder() function means that we eventually get one task for every node in the tree. As discussed earlier, we can limit the “explosion” of task creation by using the if or final clauses in the task directives, but this is not the essence of our example.

In order to force a postorder traversal, the tasks associated with the children of a node must be complete prior to processing the node itself via the call of line 33. The taskwait directive of line 31 ensures just that, by blocking the execution of the current task running the postOrder() function, until all the child tasks it spawned are complete.

- ordered: Is used inside a parallel for region to enforce the sequential execution of the structured block it heads. So while the iterations of a for loop may be partitioned according to the schedule clause and assigned to different threads to execute out-of-order, the ordered block has to execute as if it was done sequentially. The consequence is that if two threads are assigned successive groups of loop iterations, the second thread will have to block at the entry of its ordered block, until the first thread completes its own ordered block(s).

Any type of schedule can be used in a parallel for that contains an ordered directive. The only restriction is that the parallel for must have an ordered clause specified. However, if the ordered block is executed in every iteration, a static or dynamic schedule with a chunk size of 1 should maximize the concurrency potential. On the other hand, a guided schedule will result in a mostly sequential execution.

It should be noted that the ordered directive does not have to be lexically included in a parallel for. It can just as well be in a function that is called by the loop. The ordered clause should still be included in the for pragma. A for directive with an ordered clause suffers no consequence, if it does not encounter an ordered block during the execution of its body.

In the following example, we use the ordered directive to ensure that the program's output matches the one produced by the corresponding sequential program:

```
double data[N];
#pragma omp parallel shared(data, N)
{
#pragma omp for ordered schedule(static, 1)
for(int i = 0; i < N; ++i)
{
    // process the data

    // print the results in order
#pragma omp ordered
    cout << data[i];
}
}
```

- flush: Is used to make a thread's view of shared data consistent with main memory. This is an odd statement that requires clarification. Shared data are stored in main memory locations, which are supposed to be accessible by all threads. One would expect that reading or writing to these variables involves data transfer from or modification of the corresponding memory locations. Alas, CPU caches and/or compiler optimizations cause deviations from these expectations: shared data may be held in disjoint, CPU-specific cache memories, or even CPU registers for faster access. So, when a shared variable is modified, this modification may not propagate to the appropriate main memory location immediately. A thread running on another core may get "stale" data if it tries to access this variable before the other CPU's cache and the main memory become consistent again. The flush directive is like a memory fence: all memory operations, initiated before the flush, must complete before the flush can complete, i.e., the modifications have to propagate from the cache/registers to main memory. All operations that follow the flush directive cannot commence before the flush is complete. The flush is a stand-alone directive that affects only the thread that executes it. It is only accompanied with an optional list of variables that will be restored to a consistent state:

```
#pragma omp flush [(list_of_variables)]
```

If the list is missing, _all_ thread-visible data return to a consistent state. Both the modified and the unchanged data by a thread are affected: the modified have to be stored to the main memory _before_ the flush can complete, and the unchanged have to be read again from the main memory (refreshed) _after_ the flush is complete.

An implicit flush operation takes place when one of the following occurs:

- a barrier directive,
- upon entry to and exit from parallel, critical, and ordered regions,
- upon exit from a work-sharing region, unless a nowait clause is specified,
- upon entry to and exit from an atomic operation,
- during any OpenMP lock operation that causes the lock to be set or unset (e.g., omp_set_lock, omp_test_lock, etc.),
- immediately before and immediately after every task scheduling point.

The extent of the above list means that under normal circumstances, an explicit flush directive is not necessary. The flush directive is a low-level synchronization directive as it affects not one thread only. This is both an asset, as it can be used to optimize coordination between subsets of threads, and a drawback, as it demands careful design in order to avoid logical programming errors.

In Listing 8.29, we use the flush directive to send a signal between two threads.

Listing 8.29: Using the flush directive to propagate a signal in the form of a shared Boolean between two threads.

```
// File: flush_test.cpp

bool flag = false;
#pragma omp parallel sections default(none) shared(flag, cout)
{
#pragma omp section
{
// wait for signal
while (flag == false)
#pragma omp flush(flag)
// do something
cout << "First section\n";
}
#pragma omp section
{
// do something first
cout << "Second section\n";
sleep(1);
// signal other section
flag = true;
#pragma omp flush(flag)
}
}
```

The first flush directive on line 12 ensures that an updated value for flag is fetched every time from the main memory. The second directive on line 26 makes the main memory consistent with the updated state of the flag Boolean.
Would this not work without the flush directives? This is a question that cannot be answered outside the context of a particular execution platform. We have to know how the target platform treats cache updates. The flush directive allows us to keep memory consistent in a cross-platform way without considering the restrictions of the underlying machine.

## 8.7 Cancellation constructs

A cancellation construct allows the termination of the innermost region that encloses it. It is a convenient way for controlling the flow of parallel execution when conditions dictate it, but OpenMP restrictions prohibit typical C++ flow control. For example, parallel for mandates the use of canonical loop forms, i.e., a single point of entry and a single point of exit. There is no way to leave a parallel for loop before completing all the iterations, unless we could somehow make all the team threads aware of the termination and make them coordinate accordingly.
Cancellation is implemented with the use of two directives:

- 1. cancel: used to establish/declare to the OpenMP runtime that a parallel region should be canceled.
- 2. cancellation point: allows the executing thread to check if cancellation has been activated.

The use of the cancellation point directive is not mandatory. Cancellation can be also detected by a thread when a barrier (explicit or implicit) is encountered. When a thread detects a cancellation event, it transfers execution to the end of the canceled region. When all the team threads reach this implicit barrier, either by discovering the cancellation or by completing their assigned load, normal execution can resume.

The syntax of the two directives involves naming the enclosing construct affected:

```
#pragma omp cancel affected_construct [if (logical_expr)]
#pragma omp cancellation point affected_construct
```

where affected_construct can be one of parallel, for, sections, or taskgroup.
The following example shows how these constructs work with a parallel for:
