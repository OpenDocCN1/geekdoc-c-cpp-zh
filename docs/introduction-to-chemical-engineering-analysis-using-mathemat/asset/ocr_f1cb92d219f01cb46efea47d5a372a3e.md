# The spherical tank

The following is a simple case of filling a spherical tank. The liquid flow into the tank is again a constant and we wish to be able to predict the level as function of time.

![](bbox=[0.353, 0.196, 0.672, 0.382])

The total mass balance statement is as usual:

```
dV[r[t]]/dt = q
```

The differential change in volume differential level change:

```
dV[r[t]] = Adh[t] = pi*r[t]^2*dh[t]
```

and therefore

```
r[t]^2 * dh[t]/dt = q/pi
```

Next, a relationship between r [ t ] and h [ t ] is required. The triangle in the left lower quadrant of the circular face of the sphere has an hypoteneuse of R, and two legs one of which is r [ t ] and the other is R - h [ t ]. Just as in the case of the semi-cylindrical trough, the Pythagorean theorem can be applied to this right triangle to give:

```
R^2 = r[t]^2 + (R - h[t])^2
```

And once again we can solve for r [ t ] in terms of h [ t ]:

```
Remove[R, r, h]
Solve[R^2 == r[t]^2 + Expand[(R - h[t])^2], r[t]]
{{r[t] -> -Sqrt[2 R - h[t]] Sqrt[h[t]]}, {r[t] -> Sqrt[2 R - h[t]] Sqrt[h[t]]}}
```