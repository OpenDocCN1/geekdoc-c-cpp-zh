```
1 : if(f > 0)
2 :   if(d < 0 or d > f) return NO_INTERSECTION;
3 : else
4 :   if(d > 0 or d < f) return NO_INTERSECTION;
```

After this test, it is guaranteed that \(0 \le s \le 1\). The same is then done for \(t = e/f\) (by replacing \(d\) by \(e\) in the code). If the routine has not returned after this test, the line segments do intersect, since the \(t\)-value is then also valid.

Source code for an integer version of this routine is available on the web [61], and is easily converted for use with floating point numbers.

# 22.15.2 Three Dimensions

Say we want to compute in three dimensions the intersection between two lines (defined by rays, Equation 22.1). The lines are again called \(\mathbf{r}_1(s) = \mathbf{o}_1 + s\mathbf{d}_1\) and \(\mathbf{r}_2(t) = \mathbf{o}_2 + t\mathbf{d}_2\), with no limitation on the value of \(t\). The three-dimensional counterpart of the perp dot product is, in this case, the cross product, since \(\mathbf{a} \times \mathbf{a} = 0\), and therefore the derivation of the three-dimensional version is much like that of the two-dimensional version. The intersection between two lines is derived below:

+   1 : \(\mathbf{r}_1(s) = \mathbf{r}_2(t)\)
+   \(\Longleftrightarrow\)
+   2 : \(\mathbf{o}_1 + s\mathbf{d}_1 = \mathbf{o}_2 + t\mathbf{d}_2\)
+   \(\Longleftrightarrow\)
+   3 : \(\begin{cases} s\mathbf{d}_1 \times \mathbf{d}_2 = (\mathbf{o}_2 - \mathbf{o}_1) \times \mathbf{d}_2 \\ t\mathbf{d}_2 \times \mathbf{d}_1 = (\mathbf{o}_1 - \mathbf{o}_2) \times \mathbf{d}_1 \end{cases}\)
+   \(\Longleftrightarrow\)
+   4 : \(\begin{cases} s(\mathbf{d}_1 \times \mathbf{d}_2) \cdot (\mathbf{d}_1 \times \mathbf{d}_2) = ((\mathbf{o}_2 - \mathbf{o}_1) \times \mathbf{d}_2) \cdot (\mathbf{d}_1 \times \mathbf{d}_2) \\ t(\mathbf{d}_2 \times \mathbf{d}_1) \cdot (\mathbf{d}_2 \times \mathbf{d}_1) = ((\mathbf{o}_1 - \mathbf{o}_2) \times \mathbf{d}_1) \cdot (\mathbf{d}_2 \times \mathbf{d}_1) \end{cases}\) (22.30)
+   5 : \(\begin{cases} s = \frac{\det(\mathbf{o}_2 - \mathbf{o}_1, \mathbf{d}_2, \mathbf{d}_1 \times \mathbf{d}_2)}{\|\mathbf{d}_1 \times \mathbf{d}_2\|^2} \\ t = \frac{\det(\mathbf{o}_2 - \mathbf{o}_1, \mathbf{d}_1, \mathbf{d}_2 \times \mathbf{d}_1)}{\|\mathbf{d}_1 \times \mathbf{d}_2\|^2} \end{cases}\)

Step 3 comes from subtracting \(\mathbf{o}_1\) (\(\mathbf{o}_2\)) from both sides and then crossing with \(\mathbf{d}_2\) (\(\mathbf{d}_1\)), and Step 4 is obtained by dotting with \(\mathbf{d}_1 \times \mathbf{d}_2\) (\(\mathbf{d}_2 \times \mathbf{d}_1\)). Finally, Step 5, the solution, is found by rewriting the right sides as determinants (and changing some signs in the bottom equation) and then by dividing by the term located to the right of \(s\) (\(t\)).