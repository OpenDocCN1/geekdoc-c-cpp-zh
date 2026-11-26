encouraged to adopt defense in depth and combine applicable mitigation strategies where appropriate.

# Closing the Race Window

Race condition vulnerabilities exist only during the race window, so the most obvious mitigation is to eliminate the race window whenever possible. This section suggests several techniques intended to eliminate race windows.

# Mutual Exclusion Mitigation

UNIX and Windows support many synchronization primitives capable of implementing critical sections within a single multithreaded application. Among the alternatives are mutex variables, semaphores, pipes, named pipes, condition variables, CRITICAL_SECTION objects, and lock variables. Once two or more conflicting race windows have been identified, they should be protected as mutually exclusive critical sections. Using synchronization primitives requires that care be taken to minimize the size of critical sections.

An object-oriented alternative for removing race conditions relies on the use of decorator modules to isolate access to shared resources [Behrends 2004]. This approach requires all access of shared resources to use wrapper functions that test for mutual exclusion.

When race conditions result from distinct processes, thread synchronization primitives can be used only if the synchronization objects are located in shared memory and are multiprocess aware. A common mitigation for implementing mutual exclusion in separate processes uses Windows named mutex objects or POSIX named semaphores. A less satisfying approach in UNIX is to use a file as a lock. Each of these strategies is explored in more detail in Section 8.5, “Race Conditions.” All synchronization of separate processes is voluntary, so these alternatives work only with cooperating processes.

As previously mentioned, synchronizing threads can introduce the potential for deadlock. An associated livelock problem exists when a process is starved from being able to resume execution. The standard avoidance strategy for deadlock is to require that resources are captured in a specific order. Conceptually, all resources that require mutual exclusion can be numbered as r1, r2, ... rn. Deadlock is avoided as long as no process may capture resource rk unless it first has captured all resources rj, where j < k.

# Thread-Safe Functions

In a multithreaded application, it is insufficient to ensure that there are no race conditions within the application’s own instructions. It is also possible that invoked functions could be responsible for race conditions.

When a function is advertised to be thread-safe, it means that the author believes this function can be called by concurrent threads without the function being responsible for any race condition. Not all functions, even those provided by operating system APIs, should be presumed thread-safe. When a function must be thread-safe, it is wise to consult its documentation. If a non-thread-safe function must be called, then it should be treated as a critical region with respect to all other calls of conflicting code.

# Use of Atomic Operations

Synchronization primitives rely on operations that are atomic (indivisible). When either EnterCriticalRegion() or pthread_mutex_lock() is called, it is essential that the function not be interrupted until it has run to completion. If the execution of one call to EnterCriticalRegion() is allowed to overlap with the execution of another (perhaps invoked by a different thread) or to overlap with a LeaveCriticalRegion() call, then there could be race conditions internal to these functions. It is this atomic property that makes these functions useful for synchronization.

# Reopening Files

Reopening a file stream should generally be avoided but may be necessary in long-running applications to avoid depleting available file descriptors. Because the file name is reassociated with the file each time it is opened, there are no guarantees that the reopened file is the same as the original file.

One solution, shown in Example 8.16, is to use a check-use-check pattern. In this solution, the file is opened using the open() function. If the file is opened successfully, the fstat() function is used to read information about the file into the orig_st structure. After the file is closed and then reopened, information about the file is read into the new_st structure, and the st_dev and st_ino fields in orig_st and new_st are compared to improve identification.

# Example 8.16. Check-Use-Check Pattern

Click here to view code image

```
01 struct stat orig_st;
```