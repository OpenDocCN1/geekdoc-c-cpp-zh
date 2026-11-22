Substituting Eq. (19.5) into Eq. (19.2) and collecting terms gives (Fig. 19.3b)

```
f(t) = A_0 + A_1 \cos(\omega_0 t) + B_1 \sin(\omega_0 t)
```

where

```
A_1 = C_1 \cos(\theta) \qquad B_1 = -C_1 \sin(\theta)
```

Dividing the two parts of Eq. (19.7) gives

```
\theta = \arctan\left(-\frac{B_1}{A_1}\right)
```

where, if $A_1 < 0$, add $\pi$ to $\theta$. Squaring and summing Eq. (19.7) leads to

```
C_1 = \sqrt{A_1^2 + B_1^2}
```

Thus, Eq. (19.6) represents an alternative formulation of Eq. (19.2) that still requires four parameters but that is cast in the format of a general linear model [recall Eq. (17.23)]. As we will discuss in the next section, it can be simply applied as the basis for a least-squares fit.

Before proceeding to the next section, however, we should stress that we could have employed a sine rather than a cosine as our fundamental model of Eq. (19.2). For example,

```
f(t) = A_0 + C_1 \sin(\omega_0 t + \delta)
```

could have been used. Simple relationships can be applied to convert between the two forms

```
\sin(\omega_0 t + \delta) = \cos\left(\omega_0 t + \delta - \frac{\pi}{2}\right)
```

and

```
\cos(\omega_0 t + \theta) = \sin\left(\omega_0 t + \theta + \frac{\pi}{2}\right)
```

In other words, $\theta = \delta - \pi/2$. The only important consideration is that one or the other format should be used consistently. Thus, we will use the cosine version throughout our discussion.

# 19.1.1 Least-Squares Fit of a Sinusoid

Equation (19.6) can be thought of as a linear least-squares model

```
y = A_0 + A_1 \cos(\omega_0 t) + B_1 \sin(\omega_0 t) + e
```

which is just another example of the general model [recall Eq. (17.23)]

```
y = a_0 z_0 + a_1 z_1 + a_2 z_2 + \cdots + a_m z_m + e
```

where $z_0 = 1, z_1 = \cos(\omega_0 t), z_2 = \sin(\omega_0 t)$, and all other $z$'s = 0. Thus, our goal is to determine coefficient values that minimize

```
S_r = \sum_{i=1}^{N} \{y_i - [A_0 + A_1 \cos(\omega_0 t_i) + B_1 \sin(\omega_0 t_i)]\}^2
```