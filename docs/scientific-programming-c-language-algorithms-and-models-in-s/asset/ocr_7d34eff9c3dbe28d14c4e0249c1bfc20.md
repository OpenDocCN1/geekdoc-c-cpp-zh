The simulation of a single two-dimensional random walk trajectory is not very different from the one in one dimension.

We define the position vector as a struct

```
struct x {
  long int x1, x2;
} position;
```

At a given time, the position is incremented by means of the following statements

```
if (r < 0.25) {
  position.x1 += 1;
} else if (r < 0.5) {
  position.x1 -= 1;
} else if (r < 0.75) {
  position.x2 += 1;
} else {
  position.x2 -= 1;
}
```

where r is a random number uniformly distributed between 0 and 1. Figure 12.7 shows a parametric plot of the x2– component of the walk in function of the x1–component. Every black point drawn on the plane corresponds to a different time. For the example in question, we have a million points. The traveler first explored the region where both x1 and x2 are positive, he then wandered for a long time around the origin and finally moved into the opposite direction where both x1 and x2 are negative. Note that the traveler trajectory seems to cover a two-dimensional surface rather than a one-dimensional curve. Indeed, an important mathematical property of random walks is the fact that they visit a dense region in two dimensions. The property which says that the traveled distance is proportional to the square root of time can be interpreted in two ways. On the one hand, it implies that the walk slowly moves away from the origin. On the other hand, this means that within a given region “many” points are visited. In a time t, the random walk visits t points in a region which contains O(t^(3/2)) points. Therefore, for D <= 2 the visited points are dense.

A code which helps to compute the probability distribution P_t(x) does not represent any additional difficulty with respect to what we discussed so far. For example, we could save the two coordinates at some given time instances to a file. We then need a simple code to compute the corresponding histograms starting from the coordinate values, which are just the normalized probability distributions. For example, we choose to save the data of each time instance which is a power of 10. Performing a total of 10^5 steps