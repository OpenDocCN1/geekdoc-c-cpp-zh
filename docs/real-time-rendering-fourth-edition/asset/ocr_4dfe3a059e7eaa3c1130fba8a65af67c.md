![](bbox=[0.22, 0.1, 0.78, 0.33])

Figure 17.6. An illustration of how repeated linear interpolation works for Bézier curves. In this example, the interpolation is done a repeated number of times. This is shown for five control points, p_0^0, ..., p_4^0. The points p_i^1 are found by interpolating between p_i^0 and p_{i+1}^0 and read from bottom up. Thus, p_0^1 is formed from weighing p_0^0 with weight 1-t and added with p_1^0 weighted by t. This is done until the point of the curve p(t) is obtained at the top. _(Illustration after Goldman [551].)_

we have p_0^1 = d, p_1^1 = e, and p_2^0 = f. The Bézier curve for n+1 control points can be described with the recursion formula shown below, where p_i^0 = p_i are the initial control points:

```
$$\mathbf{p}_i^k(t) = (1-t)\mathbf{p}_i^{k-1}(t) + t\mathbf{p}_{i+1}^{k-1}(t), \quad \begin{cases} k = 1 \dots n, \\ i = 0 \dots n-k. \end{cases}$$
```

Note that a point on the curve is described by p(t) = p_0^n(t). This is not as complicated as it looks. Consider again what happens when we construct a Bézier curve from three points, p_0, p_1, and p_2, which are equivalent to p_0^0, p_1^0, and p_2^0. Three controls points means that n=2. To shorten the formulae, sometimes p_i^0 and (t) is dropped from the p's. In the first step k=1, which gives p_0^1 = (1-t)p_0 + tp_1, and p_1^1 = (1-t)p_1 + tp_2. Finally, for k=2, we get p_0^2 = (1-t)p_0^1 + tp_1^1, which is the same as sought for p(t). An illustration of how this works in general is shown in Figure 17.6.

Now that we have the basics in place on how Bézier curves work, we can take a look at a more mathematical description of the same curves.

# Bézier Curves Using Bernstein Polynomials

As seen in Equation 17.2, the quadratic Bézier curve could be described using an algebraic formula. It turns out that every Bézier curve can be described with such an algebraic formula, which means that you do not need to do the repeated interpolation. This is shown below in Equation 17.4, which yields the same curve as described by Equation 17.3. This description of the Bézier curve is called the *Bernstein form*:

```
$$\mathbf{p}(t) = \sum_{i=0}^n B_i^n(t)\mathbf{p}_i.$$
```