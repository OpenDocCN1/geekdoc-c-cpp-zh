![](bbox=[0.25, 0.08, 0.75, 0.44])

FIGURE 4.3 A triangle block showing a port location vector of length c or c' at an angle θ.

For θ ∈ [0, 2π/3), the law of sines allows one to determine the length of the side length c, i.e.,

```
\frac{\sin(B)}{h} = \frac{\sin(\pi/6)}{c} \quad (4.9a)
```

```
\Rightarrow c = \frac{h}{2\sin(5x/6 - \theta)} \quad (4.9b)
```

where the denominator is nonzero for θ ∈ [0, 2π/3). The x and y components, with respect to the local triangle coordinate system, of the port on the boundary of the block, are x = c cos(θ) and y = c sin(θ), and hence, the global port position is

```
x_{\text{port}} = x_{\text{block}} + c \cos(\theta) \quad (4.10a)
```

```
y_{\text{port}} = y_{\text{block}} - c \sin(\theta) \quad (4.10b)
```

For θ ∈ [2π/3, 4π/3], the x and y components of the port located on the boundary of the block, are x = -d and y = d tan(π - θ), where π - θ ≠ ±π/2 for θ ∈ [2π/3, 4π/3], and hence, the global port position is

```
x_{\text{port}} = x_{\text{block}} - d \quad (4.11a)
```

```
y_{\text{port}} = y_{\text{block}} - d \tan(\pi - \theta) \quad (4.11b)
```