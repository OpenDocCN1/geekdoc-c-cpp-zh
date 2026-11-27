# 10.1.3 du-Paths for Locks

Two defining and two usage nodes make the locks variable more interesting: we have DEF(locks, 13), DEF(locks, 19), USE(locks, 14), and USE(locks, 16). These yield four du-paths:

```
p1 = <13, 14>
p2 = <13, 14, 15, 16>
p3 = <19, 20, 14>
p4 = <19, 20, 14, 15, 16>
```

Du-paths p1 and p2 refer to the priming value of locks, which is read at node 13: locks has a predicate-use in the While statement (node 14); and if the condition is true (as in path p2), a computation use at statement 16. The other two du-paths start near the end of the While loop and occur when the loop repeats. If we “extended” paths p1 and p3 to include node 21,

```
p1' = <13, 14, 21>
p3' = <19, 20, 14, 21>
```

then the paths p1', p2, p3', and p4 form a very complete set of test cases for the While loop — bypass the loop, begin the loop, repeat the loop, and exit the loop. All these du-paths are definition clear.

# 10.1.4 du-Paths for totalLocks

The du-paths for totalLocks will lead us to typical test cases for computations. With two defining nodes (DEF(totalLocks, 10) and DEF(totalLocks, 16)) and three usage nodes (USE(totalLocks, 16), USE(totalLocks, 21), USE(totalLocks, 24)), we might expect six du-paths. Let us take a closer look.

Path p5 = <10, 11, 12, 13, 14, 15, 16> is a du-path in which the initial value of totalLocks (0) has a computation use. This path is definition clear. The next path is problematic: p6 = <10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21>

Path p6 ignores the possible repetition of the while-loop. We could highlight this by noting that the subpath <16, 17, 18, 19, 20, 14, 15> might be traversed several times. Ignoring this for now, we still have a du-path that fails to be definition clear. If a problem occurs with the value of totalLocks at node 21 (the Output statement), we should look at the intervening DEF(totalLocks, 16) node.

The next path contains p6; we can show this by using a path name in place of its corresponding node sequence:

```
p7 = <10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24>
p7 = < p6, 22, 23, 24>
```

Du-path p7 is not definition clear because it includes node 16.