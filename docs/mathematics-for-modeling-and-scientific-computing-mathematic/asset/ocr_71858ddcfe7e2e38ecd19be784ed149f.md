![](bbox=[0.22, 0.12, 0.78, 0.45])

Figure 2.4. Solution of the radiation transfer problem using the shooting method: solution obtained

# 2.1.2.5. Interpretation as a minimization problem

It can also be interesting to interpret equation [2.11] as the solution of the minimization problem

```
min { J(u), u \in H_0^1[0,1] },
```

```
where J(u) = \int_0^1 \left( \frac{1}{2} \left| \frac{du}{dx}(x) \right|^2 + \sigma \left( \frac{|u|^5}{5} - u T_{\text{ref}}^4 \right)(x) \right) dx.
```

Using lemma 2.1, we will confirm that the functional J is well defined on H_0^1[0,1] and strictly convex. More specifically, we note that

```
J(u+h) - J(u) = \int_0^1 \left( \frac{du}{dx} \frac{dh}{dx}(x) + \sigma \left( |u|^3 u - T_{\text{ref}}^4 \right) h(x) \right) dx + R(u,h),
R(u,h) = \int_0^1 \left( \frac{1}{2} \left| \frac{dh}{dx}(x) \right|^2 + \sigma \int_0^1 (1-\theta) 4 |u + \theta h|^3 |h|^2(x) d\theta \right) dx
```