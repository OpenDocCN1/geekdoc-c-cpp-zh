Since this is a fundamental concept, many algorithms are being developed to compute the convex hull. Among these algorithms are brute force, gift wrapping, divide-and-conquer, and quickhull.

# 7.2 Algorithms for Computing the Convex Hull

# 7.2.1 Gift Wrapping Algorithm

The gift wrapping algorithm [2], also known as Jarvis March, is the simplest concept of a convex hull algorithm. It begins by identifying the leftmost point as the current point from which to start. In other words, the leftmost point is the point with the minimum value of the x-coordinate. The reason why the leftmost point is selected is because the point is absolutely one of the convex hull nodes. The leftmost point selected as the initial convex hull node is known as p. In order to find the next point, q, imagine that we are standing at the current point, p, and at the same time we are looking at the rest of the points simultaneously. The point that is the furthest to our right side is the point to be selected as the next convex hull node or as point q. Again, the same condition for finding the next point, r, or the next nodes for the convex hull when standing at point q is followed. Note that the selection point for the triplet p, q, and r must strictly follow a counterclockwise orientation.

Once the first triplet has been selected, then the next point p will be updated with the previous q while the next point q will be updated with the previous r. The next point r will be the point that is the furthest from the current point q, and again the triplet p, q, and r is following a counterclockwise orientation. This procedure must be repeated until the first convex hull node is reached. Figure 74 illustrates the execution of the gift wrapping algorithm to compute the convex hull.

The algorithm to find the convex hull using gift wrapping can be summarized as follows:

```
Given: Set P of all points in a two-dimensional domain
Problem: To find the convex hull of P
Initialization:
p = min x;/the leftmost point
Select q;//the furthest point to the right side of current p
Select r;//the furthest point to the right side of current q
//Orientation of (p, q, r) must be counterclockwise
Process:
While (r != min x)
  Update p = q;
  Update q = r;
  Select r;
Endwhile
Output: The convex hull of P
```

# 7.2.2 Graham's Scan Algorithm

The bottom-most point among the set of points, which is the point with the minimum value of the y-coordinate needs to be determined. This can be achieved by sorting the