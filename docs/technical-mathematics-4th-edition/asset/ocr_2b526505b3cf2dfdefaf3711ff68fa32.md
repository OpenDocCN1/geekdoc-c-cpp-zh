| \(\theta\) | \(0^\circ\) | \(10^\circ\) | \(20^\circ\) | \(30^\circ\) | \(40^\circ\) | \(50^\circ\) | \(60^\circ\) | \(70^\circ\) | \(80^\circ\) | \(90^\circ\) |
|---|---|---|---|---|---|---|---|---|---|---|
| \(r = \sin 3\theta\) | 0 | 0.5 | 0.87 | 1 | 0.87 | 0.5 | 0 | -0.5 | -0.87 | -1 |
| \(\theta\) | \(90^\circ\) | \(100^\circ\) | \(110^\circ\) | \(120^\circ\) | \(130^\circ\) | \(140^\circ\) | \(150^\circ\) | \(160^\circ\) | \(170^\circ\) | \(180^\circ\) |
| \(r = \sin 3\theta\) | -1 | -0.87 | -0.5 | 0 | 0.5 | 0.87 | 1 | 0.87 | 0.5 | 0 |

A curve of this type is called a rose. This rose has three petals.

![](bbox=[0.105, 0.095, 0.285, 0.25])

Figure 10.61

# ROSES

Any polar equation of the form \(r = \sin n\theta\) or \(r = \cos n\theta\), where \(n\) is a positive integer, is a rose. If \(n\) is an odd number, the rose will have \(n\) petals. If \(n\) is an even number, the rose will have \(2n\) petals.

![](bbox=[0.105, 0.42, 0.285, 0.6])

Figure 10.62

For many functions, polar equations are much simpler to work with than are rectangular equations (and vice versa). A good example of this will be seen in a later chapter. Another type of polar graph is demonstrated by the graph of the polar equation \(r = 2 + 2 \cos \theta\). The graph of this equation is shown in Figure 10.62. The curve in Figure 10.62 is called a cardioid because of its heart shape. In Exercise Set 10.7, we will graph other polar equations. If the curve has a special name, we will give that name.

# CONVERTING BETWEEN POLAR AND RECTANGULAR EQUATIONS

There are times when you may need to convert a polar equation to a rectangular equation.

You saw how to convert the polar form of a set of coordinates to the rectangular form in Example 10.41. In general, to convert a polar point \((r, \theta)\) to \((x, y)\), use the conversions:

```
x = r cos \theta
y = r sin \theta
```

To convert an entire equation, you must convert _all_ the points at once. That is not as difficult as it sounds. We must express \(r\) and \(\theta\) in terms of \(x\) and \(y\), so we need the conversions:

```
r = \sqrt{x^2 + y^2}
\theta = \tan^{-1} \left( \frac{y}{x} \right)
```