+   - Using excessive disk space
+   - Inserting many keys with the same hash code into a hash table, consequently triggering worst-case performance (O(n^2)) rather than average-case performance (O(n))
+   - Initiating many connections where the server allocates significant resources for each (the traditional SYN flood attack, for example)

Rules regarding denial-of-service attacks and their prevention resulting from resource exhaustion include the following:

| Rule | Page |
| :--- | :--- |
| FIO03-J. Remove temporary files before termination | 483 |
| FIO04-J. Close resources when they are no longer needed | 487 |
| FIO07-J. Do not let external processes block on input and output streams | 500 |
| FIO14-J. Perform proper cleanup at program termination | 519 |
| IDS04-J. Limit the size of files passed to ZipInputStream | 43 |
| MET12-J. Do not use finalizers | 248 |
| MSC04-J. Do not leak memory | 638 |
| MSC05-J. Do not exhaust heap space | 647 |
| SER10-J. Avoid memory and resource leaks during serialization | 563 |
| TPS00-J. Use thread pools to enable graceful degradation of service during traffic bursts | 418 |
| TPS01-J. Do not execute interdependent tasks in a bounded thread pool | 421 |
| VNA03-J. Do not assume that a group of calls to independently atomic methods is atomic | 317 |

# Concurrency-Related Denial of Service

Some denial-of-service attacks operate by attempting to induce concurrency-related problems, such as thread deadlock, thread starvation, and race conditions.

Rules regarding prevention of denial-of-service attacks resulting from concurrency issues include the following:

| Rule | Page |
| :--- | :--- |
| LCK00-J. Use private final lock objects to synchronize classes that may interact with untrusted code | 332 |
| LCK01-J. Do not synchronize on objects that may be reused | 339 |