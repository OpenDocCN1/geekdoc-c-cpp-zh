
## Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

## Python for AS-Level (High School) Mathematics

High School students around the world study mathematics without much technology; however, more and more countries are now incorporating this into their syllabi. This is true for the new A-Level Mathematics syllabus introduced in the UK in 2017; unfortunately, this only extends to graphing calculators in this country. This chapter shows students and teachers of A-Level (High School) Mathematics how to use Python to gain a deeper understanding of the subject whilst at the same time learning to code. The author will refer to A-Level Maths only from now on, as the material in this chapter is taken from the UK syllabus. A-Level Mathematics students and teachers should read Sections 2.2 and 2.3 before starting on this chapter. Section 3.2 shows how animations and interactive plots can be used to give a deeper understanding.

For the mathematical theory, see [1], and to access thousands of practice A-Level Mathematics questions, the reader is directed to [2]. For AS Level, see [3]. For High School Math, see [5] and [6]. Conrad Wolfram provides an education blueprint for the AI age, [7], proposing Mathematics as a computational subject.

## Aims and Objectives:

- To use Python to aid in the study of AS-Level Mathematics.

At the end of the chapter, the reader should be able to

- solve problems from the AS-Level syllabus;
- use Python to check hand-written solutions;
- create new problems for added practice;
- gain a deeper understanding of mathematics.

The topics covered in this chapter include:

## AS-Level Mathematics Topics

- 1. Indices and Surds
- 2. Quadratic Equations
- 3. Equations and Inequalities
- 4. Coordinate Geometry
- 5. Trigonometry
- 6. Polynomials
- 7. Graphs and Transformations
- 8. The Binomial Expansion
- 9. Differentiation
- 10. Integration
- 11. Vectors
- 12. Exponentials and Logs
- 13. Data Collection
- 14. Data Processing
- 15. Probability
- 16. The Binomial Distribution
- 17. Hypothesis Testing
- 18. Kinematics
- 19. Forces and Newton's Laws
- 20. Variable Acceleration
- 21. Proof

## 4.1 AS-LEVEL MATHEMATICS (PART 1)

Historically, in the first year of an A-Level Maths course, students cover AS-Level material, and in the second year, they move on to A-Level material. This first section covers material from the AS-Level syllabus by means of example.

### 1. Indices and Surds:

- (a) Solve for x: 8^x = 0.8.
- (b) Simplify (i) (2 + 2√2)(-√2 + 4); (ii) 6/√72; (iii) (1 + √3)^4.

```
from sympy import *
x = symbols("x")
solve(8**x - 0.8 , x)
simplify((2 + 2 * sqrt(2))*(-sqrt(2) + 4))
simplify(6 / (5 * sqrt(2)))
expand((1 + sqrt(3))**4)
```

Solutions:

- (a) x = -0.107039364962454; (b) (i) 4 + 6√2; (ii) 2√2/5; (iii) 16√3 + 28.

### 2. Quadratic Equations: Solve the quadratic equation: 3x^2 - 4x - 5 = 0.

```
from sympy import *
x = symbols("x")
solve(3 * x**2 - 4 * x - 5 , x)
```

Solutions:

[\frac{2}{3} + \frac{\sqrt{79}}{3}, -\frac{\sqrt{79}}{3}].

### 3. Simultaneous Equations and Inequalities:

- (a) Solve the simultaneous equations: 2x + y = 4 and x^2 - y = 4.
- (b) Solve the inequality: x^2 - 4x + 1 >= x - 3.

```
from sympy import *
x , y = symbols("x y")
solve((2 * x + y - 4 , x**2 - y - 4) , x , y)
solve((x**2 - 4 * x + 1 >= x - 3) , x)
```

Solutions:

- (a) [(-4, 12], (2, 0)]; (b) {4 <= x /\ x < \infty} \/ \sqrt{x} <= 1 /\ -\infty < x}.

### 4. Coordinate Geometry: Plot the circle x^2 + y^2 - 2x - 2y - 23 = 0 and the tangent line 4x - 3y - 26 = 0 on one graph. See Figure 4.1.

```
import numpy as np
import matplotlib.pyplot as plt
# Set the dimensions of the figure.
fig = plt.figure(figsize = (6, 6))
x, y = np.mgrid[-6:8:100j, -6:8:100j]
z = x**2 + y**2 - 2 * x - 2 * y
# You can plot multiple contours if desired.
plt.contour(x, y, z, levels = [23])
x = np.linspace(2, 8, 100)
y = (4 * x - 26) / 3
plt.plot(x, y)
plt.xlabel("x")
plt.ylabel("y")
plt.show()
```

### 5. Trigonometry: Plot the functions y = 2sin(3t) and y = 3cos(2t - \pi) on one graph. See Figure 4.2.

```
import numpy as np
import matplotlib.pyplot as plt
t = np.linspace(-2 * np.pi, 2 * np.pi, 100)
# LaTeX code in labels.
plt.plot(t, 2 * np.sin(3 * t), label = "$2\sin(3t)$")
plt.plot(t, 3 * np.cos(2 * t - np.pi), label = "$3\cos(2t-\pi)$")
legend = plt.legend()
plt.show()
```

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_68_0.png)

Figure 4.1 The circle \(x^2 + y^2 - 2x - 2y - 23 = 0\), and the tangent line \(4x - 3y - 26 = 0\).

### 6. Polynomials:

- (a) Factorize: \(2x^4 - x^3 - 4x^2 - 5x - 12\).
- (b) Expand: \((x^2 - x + 1)(x^3 - x^2 + x)\).

```
from sympy import *
x = Symbol("x")
p1 = factor(2 * x**4 - x**3 - 4*x**2 - 5 * x - 12)
p2 = expand((x**2 - x + 1) * (x**3 - x**2 + x))
print(p1)
print(p2)
```

Solutions:

\(p1 = (2*x+3)((x**3-2*x**2+2x-4); p2 = x**5-2*x**4+4+3*x**3-2*x**2+2x.\)

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_68_1.png)

Figure 4.2 The functions \(y = 2 \sin(3t)\) and \(y = 3 \cos(2t - \pi)\).

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_69_0.png)

Figure 4.3 The functions $y = 2\sin(3t)$ and $y = 3\cos(2t - \pi)$.

### 7. Graphs and Transformations: Plot the functions $y_1 = 2sin(t)$ and $y_2 = 2 + 2sin(3t + \pi)$ on one graph. See Figure 4.3.

```
import numpy as np
import matplotlib.pyplot as plt
t = np.linspace(-2 * np.pi, 2 * np.pi, 100)
plt.plot(t, np.sin(t), t, 2 + 2 * np.sin(3 * t + np.pi))
plt.xlabel("t")
plt.ylabel("$y_1, y_2$")
plt.show()
```

### 8. The Binomial Expansion:

- (a) Expand $(1 - 2x)^6$.
- (b) Plot the graph of $B(n) = (1 + \frac{1}{n})^n$. See Figure 4.4.

```
from sympy import expand, Symbol
import numpy as np
import matplotlib.pyplot as plt
x = Symbol("x")
p1 = expand((1 - 2 * x)**6)
print("(1 - 2 * x)**6 =", p1)
n = np.linspace(1, 100, 100)
plt.plot((1 + 1 / n)**n)
plt.xlabel("n")
plt.ylabel("B(n)")
plt.show()
```

Solutions:

- (a) $64 * x ** 6 - 192 * x ** 5 + 240 * x ** 4 - 160 * x ** 3 + 60 * x ** 2 - 12 * x + 1$.

### 9. Differentiation: Determine the first and second derivatives of $y = x^7 - 4x^5$.

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_70_0.png)

```
from sympy import diff, Symbol
x = Symbol("x")
dy = diff(x**7 - 4 * x**5 , x)
print(dy)
d2y = diff(x**7 - 4 * x**5 , x , 2)
print(d2y)
```

Solutions:

$dy = 7 * x ** 6 - 20 * x ** 4; d2y = 2 * x ** 3 * (21 * x ** 2 - 40)$.

### 10. Integration:

- (a) Integrate $I_1 = \int x^4 + 3x^3 - 8 dx$.
- (b) Integrate $I_2 = \int_{x=0}^{\pi} \sin(x) \cos(x) dx$.

```
from sympy import *
x = Symbol("x")
i1 = integrate(x**4 + 3 * x**3 - 8)
print("I_1 =", i1, "+ C")
i2 = integrate(sin(x) * cos(x), (x, 0, pi))
print("I_2 =", i2)
```

Solutions:

$(a) I_1 = x ** 5/5 + 3 * x ** 4/4 - 8 * x + c; (b) I_2 = 0$.

## 4.2 AS-LEVEL MATHEMATICS (PART 2)

This second section covers more material from the first year AS-Level syllabus by means of example.

### 11. Vectors: Given that $\underline{u} = (1, 3)$ and $\underline{v} = (3, -5)$, determine

- (a) $\underline{w} = 2\underline{u} + 3\underline{v}$;
- (b) the distance between $\underline{u}$ and $\underline{v}$.

```
from sympy import *
import numpy as np
u = np.array([1, 3])
v = np.array([3, -5])
w = 2 * u + 3 * v
print('w =', w)
print('v =', v)
d = np.linalg.norm(u - v)
print('norm(u-v) =', d)
```

Solutions:

(a) w = [11; -9]; (b) norm(u - v) = 8.246211251235321.

### 12. Exponentials and Logarithms:

- (a) Determine e^10 and log10(22026.4658).
- (b) Solve the equation 7^(x-3) = 4.

```
import numpy as np
from sympy import *
exp10 = np.exp(10)
print('exp(10) =', exp10)
log10 = np.log(22026.4658)
print('log(22026.4658) =', log10)
x = Symbol('x')
sol = solve(7**(x-3) - 4)
print("The solution to ", "7**(x-3)=4 is", sol)
```

Solutions:

(a) e^10 = 22026.465794806718, log(22026.4658) ≈ 10.0; (b) x = log(1372)/log(7).

### 13. Data Collection:

- (a) Select a list of 10 random numbers from a list of the first 25 natural numbers.
- (b) Select a list of 10 random numbers from a list of the first 100 even natural numbers.

```
import math, random, statistics
a = list(range(1, 26))
data1 = random.sample(a, 10)
print('d1 =', data1)
b = list(range(2, 102, 2))
data2 = random.sample(b, 10)
print('d2 =', data2)
```
