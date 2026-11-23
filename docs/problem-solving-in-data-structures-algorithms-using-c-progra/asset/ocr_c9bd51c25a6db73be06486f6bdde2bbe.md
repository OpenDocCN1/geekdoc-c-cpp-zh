T(N) = 2T(N/2) + N + N + 6N = O(nlogn)

```
// Finds closest pair of points
// Input: A set of n points sorted by coordinates
// Output: Distance between closest pair
Algorithm ClosestPair(P)
if n < 2 then
    return ∞
else if n = 2 then
    return distance between pair
else
    m = median value for x coordinate
    δ₁ = ClosestPair(points with x < m)
    δ₂ = ClosestPair(points with x > m)
    δ = min(δ₁, δ₂)
    δ₃ = process points with m -δ < x < m + δ
return min(δ, δ₃)
```

First pre-process the points by sorting them in X and Y coordinates. Use two separate lists to keep these sorted points.

Before recursively solving sub-problem pass the sorted list for that sub-problem.