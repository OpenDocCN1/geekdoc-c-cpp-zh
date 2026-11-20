
## Edge Flips

- edge e in triangulation is said to be flippable if e has two incident faces (i.e., is not on triangulation boundary) and union of these two faces is strictly convex quadrilateral q.

- if e is flippable, a valid triangulation is obtained if e is deleted from triangulation and replaced by other diagonal e' of quadrilateral q

- such transformation is known as edge flip

- edge-flip example:

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1656_0.png)

- number of different triangulations of n vertices is upper bounded by \(\binom{n}{2} = \frac{n^2-n}{2}\), which is \(O(n^2)\)

- all triangulations of a set of vertices have the same number of edges

- every triangulation is reachable from every other triangulation by edge flips

- given flippable edge e in triangulation with incident faces abc and dcb (whose union is strictly convex quadrilateral), determine if e is locally Delaunay

- result of predicate can be determined using in-circle test

- define:

```
localDelaunay(a,b,c,d)
=
\begin{cases}
1 & \text{inCircle}(a,b,c,d) \ge 0 \\
0 & \text{inCircle}(a,b,c,d) < 0
\end{cases}
```

- if localDelaunay(a,b,c,d) != 0, edge e is locally Delaunay

- if every flippable edge in triangulation is locally Delaunay, triangulation is Delaunay

- given flippable edge e in triangulation with incident faces abc and dcb (whose union is strictly convex quadrilateral), determine if e is locally Delaunay with preferred directions given by vectors u and v (where u and v are nonzero and neither parallel nor orthogonal)

- result of predicate can be determined using in-circle and preferred-direction tests

- define:

$\alpha(a,b,c,d,u,v) = \begin{cases} 1 & \text{prefDir}(b,c,a,d,u) > 0 \\ 0 & \text{prefDir}(b,c,a,d,u) < 0 \\ 1 & \text{prefDir}(b,c,a,d,u) = 0 \text{ and } \text{prefDir}(b,c,a,d,v) > 0 \\ 0 & \text{otherwise} \end{cases}$

- define:

localPrefDirDelaunay(a,b,c,d,u,v) =
\begin{cases}
1 & \text{inCircle}(a,b,c,d) > 0 \\
0 & \text{inCircle}(a,b,c,d) < 0 \\
\alpha(a,b,c,d,u,v) & \text{otherwise}
\end{cases}

- if (and only if) localPrefDirDelaunay(a,b,c,d,u,v) ≠ 0, edge e is locally Delaunay with preferred directions u and v

- if every flippable edge in triangulation is locally preferred-directions Delaunay, triangulation is preferred-directions Delaunay

- Lawson local optimization procedure (LOP) finds optimal triangulation of set of points via edge flips

- flippable edge said to be optimal if: 1) it is not flippable; or 2) it is flippable and satisfies some optimality criterion, such as the locally-Delaunay or preferred-directions locally-Delaunay condition

- edge said to be suspect if its optimality is currently uncertain

- initially, all flippable edges are marked as suspect

- while at least one suspect edge remains, perform following:

  - select suspect edge e

  - if edge e is optimal, mark e as not suspect; otherwise, flip e to obtain edge e', mark e' as not suspect, and mark any edges whose optimality might be affected by flip of e as suspect

- essentially, LOP simply keeps flipping (flippable) edges that are not optimal until all edges are optimal

## Finding Delaunay Triangulations with Lawson LOP

- given any triangulation of set P of points, can compute Delaunay triangulation of P using Lawson LOP

- select optimality criterion as locally-Delaunay or preferred-directions locally-Delaunay condition

- when edge flipped, which edges can have their optimality affected?

- let e denote edge being flipped

- let q denote quadrilateral formed by union of two faces incident on e

- let e' denote edge obtained by applying edge flip to e

- edges that should be marked as suspect are all flippable edges belonging to q

- for example, if edge e' was produced by flipping edge e, would need to mark all edges drawn with thicker line (as shown below) as suspect

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1661_0.png)

## Section 6.5.2

## References

- 1. U. W. Kulisch. Complete interval arithmetic and its implementation on the computer.
  In A. Cuyt, W. Kramer, W. Luther, and P. Markstein, editors, *Numerical Validation in Current Hardware Architectures*, pages 7–26.
  Springer-Verlag, Berlin, Germany, 2009.

- 2. G. Bohlender, U. Kulisch, and R. Lohner. Definition of the arithmetic operations and comparison relations for an interval arithmetic standard, Nov. 2008.

- 3. IEEE Std. 1788-2015 — IEEE standard for interval arithmetic, 2015.

- 4. H. Bronnimann, C. Burnikel, and S. Pion. Interval arithmetic yields efficient dynamic filters for computational geometry.
  *Discrete Applied Mathematics*, 109:25–47, 2001.

- 5. C. Dykken and M. S. Floater. Preferred directions for resolving the non-uniqueness of Delaunay triangulations. Computational Geometry—Theory and Applications, 34:96–101, 2006.

- 6. C. L. Lawson. Software for C^1 surface interpolation. In J. R. Rice, editor, Mathematical Software III, pages 161–194. Academic Press, New York, NY, USA, 1977.

- 7. B. Delaunay. Sur la sphere vide. Bulletin of the Academy of Sciences of the USSR, Classe des Sciences Mathematiques et Naturelle, 7(6):793–800, 1934.

- 8. J. R. Shewchuk. Adaptive precision floating-point arithmetic and fast robust geometric predicates. Discrete & Computational Geometry, 18:305–363, 1997.

- 9. S. Fortune and C. J. Van Wyk. Efficient exact arithmetic for computational geometry.
  In Proc. of Symposium on Computational Geometry, pages 163–172,
  1993.

- 10. V. Lefevre. Correctly rounded arbitrary-precision floating-point summation.
  IEEE Trans. on Computers, 2017.
  To appear.

## Section 6.6

## Cache-Efficient Code

- over time, processors have continued to become faster

- speed improvements in memory, however, have not kept pace with processors

- compared to speed of processor, main memory is *very slow*

- consequently, bottlenecks in algorithms can often be due to memory speed

- very substantial amount of complexity in modern processors devoted to reducing impact of memory latency

- particularly important feature for hiding memory latency is cache

- effective utilization of cache often critical to writing high-performance code

## Section 6.6.1

## Memory Hierarchy and Caches

## Principle of Locality

- **locality of reference**: programs do not access all code or data uniformly

- two basic types of locality:

  - 1. temporal

  - 2. spatial

- **temporal locality**: tendency to reuse same information stored in memory within relatively small time interval (e.g., code in loops, top of stack)

- example (where accesses to `i` and `sum` have good temporal locality, due to their repeated use in loop):

```
int func(int);
int sum = 0;
for (int i = 0; i < 10000; ++i) {sum += func(i);}
```

- **spatial locality**: tendency to use information stored in nearby locations in memory together (e.g., sequential code, neighbouring elements in array)

- example (where accesses to neighbouring elements of `a` have good spatial locality):

```
int a[1024];
// ...
a[42] = a[43] * a[44] + a[45];
```

- to exploit locality, memory hierarchy is employed

## Memory Hierarchy

- Registers

- Cache (E.g., L1, L2, L3)

- Memory (E.g., DRAM)

- Secondary Storage (E.g., Disk)

- Tertiary Storage (E.g., Tape)

- Increasing Latency

- Increasing Capacity

- Decreasing Cost Per Byte

- cache: fast (but relatively small) memory

- data cache (a.k.a. D cache): cache that holds only data

- instruction cache (a.k.a., I cache): cache that holds only instructions

- unified cache: cache that holds both instructions and data

- translation lookaside buffer (TLB): memory cache that stores recent translations of virtual to physical addresses

- may be several levels to cache hierarchy

- level-1 (L1) cache closest to processor, while last-level (LL) cache farthest

- when processor needs to read or write location, checks cache

- when data needed is available in cache, cache hit said to occur

- when data needed cannot be supplied by cache, cache miss said to occur

- cache may be local to single core or shared between multiple cores

- L1 cache usually on core and local to core, while higher-level caches often shared between some or all cores
