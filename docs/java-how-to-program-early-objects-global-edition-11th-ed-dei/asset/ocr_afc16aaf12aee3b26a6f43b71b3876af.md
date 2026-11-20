| Consumer reads 2 | 2 | false |
| Producer writes 3 | 3 | true |
| Consumer reads 3 | 3 | false |
| Producer writes 4 | 4 | true |
| Consumer reads 4 | 4 | false |
| Consumer tries to read. Buffer empty. Consumer waits. | 4 | false |
| Producer writes 5 | 5 | true |
| Consumer reads 5 | 5 | false |
| Consumer tries to read. Buffer empty. Consumer waits. | 5 | false |
| Producer writes 6 | 6 | true |
| Consumer reads 6 | 6 | false |
| Producer writes 7 | 7 | true |
| Consumer reads 7 | 7 | false |
| Producer writes 8 | 8 | true |
| Consumer reads 8 | 8 | false |
| Producer writes 9 | 9 | true |
| Consumer reads 9 | 9 | false |
| Producer writes 10 | 10 | true |
| Producer done producing Terminating Producer | | |
| Consumer reads 10 | 10 | false |
| Consumer read values totaling 55 Terminating Consumer | | |

Fig. 23.21 | Two threads manipulating a synchronized buffer. (Part 2 of 2.)

# 23.10 Concurrent Collections

In Chapter 16, we introduced various collections from the Java Collections API. We also mentioned that you can obtain *synchronized* versions of those collections to allow only one thread at a time to access a collection that might be shared among several threads. The collections from the `java.util.concurrent` package are specifically designed and optimized for sharing collections among multiple threads.

Figure 23.22 lists the many concurrent collections in package `java.util.concurrent`. The entries for `ConcurrentHashMap` and `LinkedBlockingQueue` are shown in **bold** because they are by far the most frequently used concurrent collections. Like the collections introduced in Chapter 16, the concurrent collections were enhanced in Java SE 8 to