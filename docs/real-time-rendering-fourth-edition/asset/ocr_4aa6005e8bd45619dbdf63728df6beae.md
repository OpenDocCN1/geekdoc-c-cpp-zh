```
1 : if (f > 0)
2 : if(d < 0 or d > f) return NO_INTERSECTION;
3 : else
4 : if(d > 0 or d < f) return NO_INTERSECTION;
```

After this test, it is guaranteed that 0 <= s <= 1. The same is then done for t = e/f (by replacing d by e in the code). If the routine has not returned after this test, the line segments do intersect, since the t-value is then also valid.

Source code for an integer version of this routine is available on the web [61], and is easily converted for use with floating point numbers.

# 22.15.2 Three Dimensions

Say we want to compute in three dimensions the intersection between two lines (defined by rays. Equation 22.1). The lines are again r1(s) = o1 + sd1 and r2(t) = o2 + td2, with no limitation on the value of t. The three-dimensional counterpart of the perp dot product is, in this case, the cross product, since a x a = 0, and therefore the derivation of the three-dimensional version is much like that of the two-dimensional version. The intersection between two lines is derived below:

+   1 : r1(s) = r2(t)
+   <=>
+   2 : o1 + sd1 = o2 + td2
+   <=>
+   3 : { s(d1 x d2) = (o2 - o1) x d2
+       td2 x d1 = (o1 - o2) x d1
+       }<=>
+   4 : { s(d1 x d2) . (d1 x d2) = ((o2 - o1) x d2) . (d1 x d2)
+       t(d2 x d1) . (d2 x d1) = ((o1 - o2) x d1) . (d2 x d1)
+       }<=>
+   5 : { s = det(o2 - o1, d2, d1 x d2) / |d1 x d2|^2
+       t = det(o2 - o1, d1, d1 x d2) / |d1 x d2|^2
+       }

Step 3 comes from subtracting o1 x o2 from both sides and then crossing with d2 (d1)., and Step 5 is obtained by dotting with d1 x d3 (d1 x d1). Finally, Step 5, the solution, is found by rewriting the right sides as determinants (and changing some signs in the bottom equation) and then by dividing by the term located to the right of s (t).