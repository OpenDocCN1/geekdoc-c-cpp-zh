
In Exercises 47–50, use a calculator or a spreadsheet to show that the statements are true.

- 47. sin(20° + 37°) = sin 20° cos 37° + cos 20° sin 37°
- 48. cos(15° + 63°) = cos 15° cos 63° − sin 15° sin 63°
- 49. tan(0.2 + 1.3) = (tan 0.2 + tan 1.3) / (1 − (tan 0.2)(tan 1.3))
- 50. sin(2.3 − 1.1) = (sin 2.3)(cos 1.1) − (cos 2.3)(sin 1.1)

In Exercises 51–54, with the help of a calculator or a spreadsheet, use the given angles as a counterexample to show that each relation is not an identity.

- 51. sin(x + y) ≠ sin x + sin y; x = 55°, y = 37°
- 52. cos(x − y) ≠ cos x − cos y; x = 68°, y = 24°
- 53. cos(x + y) ≠ cos x + cos y; x = 40°, y = 35°
- 54. tan(x − y) ≠ tan x − tan y; x = 76°, y = 37°

## Solve Exercises 55–60.

- 55. In Chapter 14, we learned that when two complex numbers are written in polar form their product is [r1(cos θ1 + j sin θ1)][r2(cos θ2 + j sin θ2)] = r1r2[cos(θ1 + θ2) + j sin(θ1 + θ2)]. Prove this formula.
- 56. Physics. A spring vibrating in harmonic motion described by the equation y1 = A1 cos(ωt + π) is subjected to another harmonic motion described by y2 = A2 cos(ωt − π). Show that y1 + y2 = −(A1 + A2) cos ωt.
- 57. Optics. When a light beam passes from one medium through another medium and emerges in a third medium of the same density as the first, the displacement d of the light beam is d = h / cos θr sin(θi − θr), where θr is the angle of refraction, θi is the angle of incidence, and h is the thickness of the medium. Show that d = h(sin θi − cos θi tan θr).
- 58. Electronics. The angle between voltage and current in an RC circuit is 45°. Develop an expression in terms of ω for i(t) in milliamperes (mA) using i(t) = Ip sin(θ − ωt), if Ip = 14.8 mA.
- 59. Meteorology. One way to measure cloud height at night is to place a light at point B so that the direction the light is pointing makes a 70° angle with the ground. An observer moves 1000 m away from the light to point A and measures the angle θ of elevation to the place where the light shines on the cloud, as shown in Figure 21.6. The height of the cloud is given by h = 1000 / (cot 70° + cot θ). Show that this formula is identical to h = (1000 sin 70° sin θ) / sin(70° + θ).

![](img/dc317dd5d49b1e251f8b6236a66beb18_1009_0.png)

- 60. Electronics. The potential difference in a certain three-phase alternator is given by V = -E [ sin(2πft - 5π/6) + sin(2πft - 7π/6) ]. Show that V = E √3 sin(2πft).

## [IN YOUR WORDS]

- 61. Describe how to develop sin(θ - φ) if you know that sin(θ + φ) = sin θ cos φ + cos θ sin φ.
- 62. Describe how to develop the tan(θ + φ) identity from the identities for sin(θ + φ) and cos(θ + φ).

## 21.3 THE DOUBLE- AND HALF-ANGLE IDENTITIES

In Section 21.2, we studied the sum and difference identities. We can use these identities to develop double-angle identities. The double-angle identities can then be used to develop some half-angle identities.

### DOUBLE-ANGLE IDENTITIES

The identity for sin(θ + φ) can be used to develop an identity for sin 2θ. To do this, calculate sin(θ + θ).

```
sin 2θ = sin(θ + θ)
= sin θ cos θ + cos θ sin θ
= 2 sin θ cos θ
```

In the same manner, we can develop cos 2θ.

```
cos 2θ = cos(θ + θ)
= cos θ cos θ - sin θ sin θ
= cos² θ - sin² θ
```

This last identity has two other forms. If we use the Pythagorean identity, sin² θ + cos² θ = 1, we get

```
cos 2θ = cos² θ - sin² θ
= (1 - sin² θ) - sin² θ
= 1 - 2 sin² θ
```

We can replace sin² θ with 1 - cos² θ and get a third version of this formula.

```
cos 2θ = cos² θ - sin² θ
= cos² θ - (1 - cos² θ)
= 2 cos² θ - 1
```

Once again, if we evaluate tan(θ + φ), we get the third double-angle identity:

```
tan 2θ = tan(θ + θ)
= (tan θ + tan θ) / (1 - tan θ tan θ)
= 2 tan θ / (1 - tan² θ)
```

This completes the list of double-angle identities.

```
sin 2θ = 2 sin θ cos θ
cos 2θ = cos² θ - sin² θ
= 2 cos² θ - 1
= 1 - 2 sin² θ
tan 2θ = 2 tan θ / (1 - tan² θ)
```

### EXAMPLE 21.14

![](img/dc317dd5d49b1e251f8b6236a66beb18_1011_0.png)

If sin x = 0.60 and x is in the second quadrant, then determine (a) sin 2x, (b) cos 2x, and (c) tan 2x.

**SOLUTIONS** We will first determine the value of cos x. Since sin x = 0.60, cos² x = 1 - sin² x = 1 - (0.60)² = 0.64 and cos x = ±√0.64 = ±0.80. Since x is in Quadrant II (see Figure 21.7), cos x = -0.80.

(a) sin 2x = 2 sin x cos x = 2(0.60)(-0.80) = -0.96

(b) cos 2x = cos² x - sin² x = (-0.8)² - (0.6)² = 0.64 - 0.36 = 0.28

(c) Since sin x = 0.60, cos x = -0.8, and tan x = sin x / cos x, we have tan x = 0.60 / -0.80 = -3/4. Thus,
tan 2x = 2 tan x / (1 - tan² x)
= 2(-3/4) / (1 - (-3/4)²)
= -3/2 / (1 - 9/16)
= -3/2 / (7/16)
= -3/2 * 16/7
= -24 / 7
≈ -3.43

**CAUTION** Don't forget that sin 2α ≠ 2 sin α and cos 2α ≠ 2 cos α. We now know that

$$\sin 2\alpha = 2 \sin \alpha \cos \alpha$$

and that

$$\cos 2\alpha = \cos^2 \alpha - \sin^2 \alpha$$

### EXAMPLE 21.15

Rewrite $\cos 4x$ in terms of $\cos x$.

**SOLUTION** Using the double-angle identity for $\cos 2\theta$, if we let $\theta = 2x$, then we get $\cos 4x = 2 \cos^2 2x - 1$. Now using the double-angle identity $\cos 2x = 2 \cos^2 x - 1$, we get

$$\begin{aligned} \cos 4x &= 2(2 \cos^2 x - 1)^2 - 1 \\ &= 2(4 \cos^4 x - 4 \cos^2 x + 1) - 1 \\ &= 8 \cos^4 x - 8 \cos^2 x + 1 \end{aligned}$$

### HALF-ANGLE IDENTITIES

If we solve $\cos 2x = 2 \cos^2 x - 1$ for $\cos x$, we get another identity—a half-angle identity.

$$\begin{aligned} \cos 2x &= 2 \cos^2 x - 1 \\ \text{or} \quad \cos^2 x &= \frac{1 + \cos 2x}{2} \end{aligned}$$

and, taking the square root of both sides,

$$\cos x = \pm \sqrt{\frac{1 + \cos 2x}{2}}$$

If we let $x = \frac{\theta}{2}$, then

$$\cos \frac{\theta}{2} = \pm \sqrt{\frac{1 + \cos \theta}{2}}$$

If we solve $\cos^2 x = 1 - 2 \sin^2 x$ for $\sin x$, we obtain

$$\sin^2 x = \frac{1 - \cos 2x}{2}$$

or

$$\sin x = \pm \sqrt{\frac{1 - \cos 2x}{2}}$$

Again, if $x = \frac{\theta}{2}$, then

$$\sin \frac{\theta}{2} = \pm \sqrt{\frac{1 - \cos \theta}{2}}$$

Since \(\tan x = \frac{\sin x}{\cos x}\) we can show that

\(\tan \frac{\theta}{2} = \pm \sqrt{\frac{1 - \cos \theta}{1 + \cos \theta}} = \frac{\sin \theta}{1 + \cos \theta} = \frac{1 - \cos \theta}{\sin \theta}\)

We have developed the following three half-angle identities.

### HALF-ANGLE IDENTITIES

\(\sin \frac{\theta}{2} = \pm \sqrt{\frac{1 - \cos \theta}{2}}\)

\(\cos \frac{\theta}{2} = \pm \sqrt{\frac{1 + \cos \theta}{2}}\)

\(\tan \frac{\theta}{2} = \pm \sqrt{\frac{1 - \cos \theta}{1 + \cos \theta}} = \frac{\sin \theta}{1 + \cos \theta} = \frac{1 - \cos \theta}{\sin \theta}\)

### EXAMPLE 21.16

If \(\cos \theta = -\frac{5}{13}\) and \(\theta\) is in the third quadrant, find the values of (a) \(\sin \frac{\theta}{2}\), (b) \(\cos \frac{\theta}{2}\), and (c) \(\tan \frac{\theta}{2}\).

**SOLUTIONS**

We need to determine which quadrant \(\frac{\theta}{2}\) is in. We know \(\theta\) is in Quadrant III, or \(\pi < \theta < \frac{3\pi}{2}\), and so \(\frac{\pi}{2} < \frac{\theta}{2} < \frac{1}{2}(\frac{3\pi}{2})\) or \(\frac{\pi}{2} < \frac{\theta}{2} < \frac{3\pi}{4}\). This means that \(\frac{\theta}{2}\) is in Quadrant II. In Quadrant II, the sine is positive, cosine is negative, and tangent is negative.

(a) \(\sin \frac{\theta}{2} = + \sqrt{\frac{1 - \cos \theta}{2}} = + \sqrt{\frac{1 - (-\frac{5}{13})}{2}} = \sqrt{\frac{9}{13}} \approx 0.832\)

(b) \(\cos \frac{\theta}{2} = - \sqrt{\frac{1 + \cos \theta}{2}} = - \sqrt{\frac{1 + (-\frac{5}{13})}{2}} = - \sqrt{\frac{4}{13}} \approx -0.555\)

(c) \(\tan \frac{\theta}{2} = - \sqrt{\frac{1 - \cos \theta}{1 + \cos \theta}} = - \sqrt{\frac{1 - (-\frac{5}{13})}{1 + (-\frac{5}{13})}} = - \sqrt{\frac{18}{8}} = - \sqrt{\frac{9}{4}} = - \frac{3}{2} = -1.500\)

We could have determined \(\tan \frac{\theta}{2}\) by using \(\frac{\sin \frac{\theta}{2}}{\cos \frac{\theta}{2}}\). With the values above, we would have gotten \(-1.499\). The error of \(0.001\) was caused by the use of approximations in parts (a) and (b).

### EXAMPLE 21.17

Prove the identity \(2 \sin \frac{x}{2} \cos \frac{x}{2} = \sin x\).

**SOLUTION**

\(2 \sin \frac{x}{2} \cos \frac{x}{2}\)
\(= 2 \left( \pm \sqrt{\frac{1 - \cos x}{2}} \right) \left( \pm \sqrt{\frac{1 + \cos x}{2}} \right)\) Replace with half-angle identities.
\(= 2 \sqrt{\frac{1 - \cos^2 x}{4}}\) Multiply.
\(= 2 \sqrt{\frac{\sin^2 x}{4}}\) Pythagorean identity.
\(= 2 \left( \frac{\sin x}{2} \right)\) Take the square root.
\(= \sin x\) Simplify.

> CAUTION Be careful when you use the double- and half-angle formulas. Begin by calculating the necessary values of \(\theta\), \(2\theta\), and \(\frac{\theta}{2}\) before they are substituted into the formula.

### APPLICATION CIVIL ENGINEERING

### EXAMPLE 21.18

A highway engineer is designing the curve at an intersection like the one shown by the photograph in Figure 21.8a. These two highways intersect at an angle \(\theta\). The edge of the highway is to join the points \(A\) and \(B\) with an arc or a circle that is tangent to the highways at these two points. Determine the relationship between the radius of the arc \(r\), the distance \(d\) of \(A\) and \(B\) from the intersection, and angle \(\theta\).

**SOLUTION**

We begin by noticing in Figure 21.8b, that \(\angle BCA\) and \(\theta\) are supplementary angles. So, \(m\angle BCA = 180^\circ - \theta\). If the center of the circle is at \(P\), then
