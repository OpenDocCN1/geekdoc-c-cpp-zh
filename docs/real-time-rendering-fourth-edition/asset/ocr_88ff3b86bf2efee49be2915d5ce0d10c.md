![](bbox=[0.11, 0.1, 0.83, 0.3])

Figure 17.39. The 4-point subdivision scheme in action. This is an interpolating scheme as the curve goes through the initial points, and in general curve P_{i+1} goes through the points of P_i. Note that the same control polygon is used in Figure 17.38.

not lie on the vertices of the initial polygon. This is because the vertices are discarded (or updated, for some schemes). In contrast, an interpolating scheme keeps all the points from the previous subdivision step, and so the limit curve P_\infty goes through all the points from P_0, P_1, P_2, and so on. This means that the scheme interpolates the initial polygon. An example, using the same polygon as in Figure 17.38, is shown in Figure 17.39. This scheme uses the four nearest points to create a new point [402]:

```
p_{2i}^{k+1} = p_i^k,
p_{2i+1}^{k+1} = (\frac{1}{2} + w)(p_i^k + p_{i+1}^k) - w(p_{i-1}^k + p_{i+2}^k). (17.59)
```

The first line in Equation 17.59 simply means that we keep the points from the previous step without changing them (i.e., interpolating), and the second line is for creating a new point in between p_i^k and p_{i+1}^k. The weight w is called a tension parameter. When w = 0, linear interpolation is the result, but when w = 1/16, we get the kind of behavior shown in Figure 17.38. It can be shown [402] that the resulting curve is C^1 when 0 < w < 1/8. For open polylines we run into problems at the endpoints because we need points outside of the polygon that we do not have. This can be solved if we reflect to the endpoint is reflected across the endpoint. So, for the start of the polyline, p_1 is reflected across p_0 to obtain p_{-1}. This point is then used in the subdivision process. The creation of p_{-1} is shown in Figure 17.40.

![](bbox=[0.15, 0.78, 0.75, 0.88])

Figure 17.40. The creation of a reflection point, p_{-1}, for open polylines. The reflection point is computed as: p_{-1} = p_0 - (p_1 - p_0) = 2p_0 - p_1.