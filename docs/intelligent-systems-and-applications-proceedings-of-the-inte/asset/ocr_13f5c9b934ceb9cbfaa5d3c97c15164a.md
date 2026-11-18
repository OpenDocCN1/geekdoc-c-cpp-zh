# Example 2.

```
Adj(G) = [
0 1 1 1 0 0
0 1 0 1 0 1
1 1 0 0 0 1
1 0 0 0 1 1
0 1 0 1 0 1
0 0 1 1 1 0
] .
```

```
S_0 = [
1 1 0
1 1 0
1 1 0
1 0 0
1 0 0
1 0 0
] , S_1 = [
1 1 0
1 0 1
0 1 1
0 0 1
0 1 0
1 0 0
] .
```

```
R(S_0) = [
2 2 2 2 2 2
2 2 2 2 2 2
2 2 2 2 2 2
2 2 2 1 1 1
2 2 2 1 1 1
2 2 2 1 1 1
] .
```

```
R(S_1) = [
2 3 3 3 2 2
3 2 3 2 3 2
3 3 2 2 2 3
3 2 2 1 2 2
3 3 2 2 1 2
2 2 3 2 2 1
] .
```

Definition 1 is "weaker" than original one [11] because of the following view-points.

+   - We do NOT consider the case of three or more shares.

+   - We can accept "reverse image" (which every pixel color is opposite) in decoded image.

Due to above two restrictions, we can reduce an increase of pixel expansion and obtain higher contrast in the reconstructed image. Please keep in mind that remark 7 mentioned latter does not match Ateniese's result (Th 5.2 in [11]) because of the difference of definitions.

**The minimum pixel expansion** For given graph G, let m*(G) be the minimum of m if GVSS-(G, m) exists. We call GVSS-(G, m) is optimal if m = m*(G). The following results are known on m*(G).

Remark 3 ([11]). m*(Kn) = min {m | n <= m c [m/2]}.

Remark 4 ([11]). m*(G) >= m*(K_omega(G)).

remark 4 gives a lower bound of m*(G), however problem to calculate the greatest clique for given graph G is known as a NP problem.