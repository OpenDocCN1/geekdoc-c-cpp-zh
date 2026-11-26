![](bbox=[0.33, 0.19, 0.7, 0.35])

Figure 22.18. An axis-aligned box with center, c, and positive half diagonal, h, is tested against a plane, π. The idea is to compute the signed distance, s, from the center of the box to the plane, and compare that to the “extent,” e, of the box. The vectors g^i are the different possible diagonals of the two-dimensional box, where h is equal to g^i in this example. Note also that the signed distance s is negative, and its magnitude is larger than e, indicating that the box is inside the plane (s + e < 0).

Why is this equivalent to finding the maximum of the eight different half diagonal projections? These eight half diagonals are the combinations: g^i = (±h_x, ±h_y, ±h_z), and we want to compute g^i · n for all eight i. The dot product g^i · n will reach its maximum when each term in the dot product is positive. For the x-term, this will happen when n_x has the same sign as h_x^i, but since we know that h_x is positive already, we can compute the max term as h_x |n_x|. Doing this for y and z as well gives us Equation 22.18.

Next, we compute the signed distance, s, from the center point, c, to the plane. This is done with: s = c · n + d. Both s and e are illustrated in Figure 22.18. Assuming that the “outside” of the plane is the positive half-space, we can simply test if s - e > 0, which then indicates that the box is fully outside the plane. Similarly, s + e < 0 indicates that the box is fully inside. Otherwise, the box intersects the plane. This technique is based on ideas by Ville Miettinen and his clever implementation. Pseudocode is below:

```
PlaneAABBIntersect(B, π)
returns({OUTSIDE, INSIDE, INTERSECTING});
1 : c = (b^max + b^min)/2
2 : h = (b^max - b^min)/2
3 : e = h_x|n_x| + h_y|n_y| + h_z|n_z|
4 : s = c · n + d
5 : if(s - e > 0) return (OUTSIDE);
6 : if(s + e < 0) return (INSIDE);
10 : return (INTERSECTING);
```