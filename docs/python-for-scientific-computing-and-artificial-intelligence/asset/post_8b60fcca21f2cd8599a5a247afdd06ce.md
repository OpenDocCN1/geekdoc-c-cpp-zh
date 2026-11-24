
## FURTHER READING

- [1] Attwood, G. (2017). Edexcel AS and A Level Mathematics, Statistics and Mechanics. Pearson Education.
- [2] CGP Books. (2021). A-Level Maths Textbook: Year 1 and 2: thousands of practice questions for the full course. Coordination Group Publications Ltd.
- [3] CGP Books. (2017). A-Level Maths for AQA: Year 1 and AS Complete Revision and Practice with Online Edition. Coordination Group Publications Ltd.
- [4] Davies, A., Velickovic, P., Buesing, L. et al. (2021). Advancing mathematics by guiding human intuition with AI. Nature 600, 70–74.
- [5] Dillon, F.L. and Martin W.G. (2017). The Common Core Mathematics Companion. Corwin.
- [6] Martin, J. (2020). High School Math Made Understandable Book 3: Math 9, 10, 11 and 12. Independently Published.
- [7] Wolfram, C. (2020). The Math(s) Fix: An Education Blueprint for the AI Age. Wolfram Media.

## Taylor & Francis

Taylor & Francis Group
http://taylorandfrancis.com

## Python for A-Level (High School) Mathematics

A-Level Mathematics is currently the most popular High School subject in the UK. For theory and examples, please see [1] and [2].

### Aims and Objectives:

- To use Python to aid in the study of A-Level Mathematics.

At the end of the chapter, the reader should be able to

- solve problems from the A-Level syllabus;
- use Python to check hand-written solutions;
- create new problems for added practice;
- gain a deeper understanding of mathematics.

The topics covered in this chapter include:

### A-Level Mathematics Topics

- 22. Trigonometry and Series
- 24. Functions
- 26. Trigonometric Functions
- 28. Trigonometric Identities
- 30. Further Integration
- 32. Vectors in 3D
- 34. Numerical Methods
- 36. Probability Distributions

- 23. Sequences and Series
- 25. Differentiation
- 27. Algebra
- 29. Further Differentiation
- 31. Parametric Equations
- 33. Differential Equations
- 35. Probability
- 37. Hypothesis Testing

- 38. Kinematics (SUVAT)
- 39. Forces and Motion
- 40. Moments
- 41. Projectiles
- 42. Friction

## 5.1 A-LEVEL MATHEMATICS (PART 1)

This first section covers material from the second year A-Level syllabus by means of example.

### 22. Trigonometry and Series: See Figure 5.1. By plotting curves, show that:

- (a) sin(t) ≈ t, near t = 0;
- (b) cos(t) ≈ 1 - t²/2, near t = 0.

```python
import numpy as np
import matplotlib.pyplot as plt

plt.figure(1)
plt.subplot(121)
t = np.linspace(-2, 2, 100)
plt.plot(t, np.sin(t), t, t)
plt.xlabel("t")
plt.ylabel("f(t)")
plt.subplot(122)
t = np.linspace(-2, 2, 100)
plt.plot(t, np.cos(t), t, 1 - t**2 / 2)
plt.xlabel("t")
plt.ylabel("f(t)")
plt.subplots_adjust(wspace=1)
plt.show()
```

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_82_0.png)

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_82_1.png)

Figure 5.1 Approximate polynomials of sin(t) and cos(t) near t = 0.

### 23. Sequences and Series: An arithmetic sequence, \(a_n = a + (n - 1)d\), has sum

\(S_n = \sum_{i=1}^n a_n = \frac{n}{2}(2a + (n-1)d),\)

and a geometric sequence \(g_n = ar^{n-1}\), has sum

\(S_n = \sum_{i=1}^n g_n = \frac{a(r^n - 1)}{r - 1}, r \neq 1.\)

Find:

- (a) \(a_{20}\) and \(S_{20}\), when \(a = 3\) and \(d = 6\);
- (b) \(g_{30}\) and \(S_{30}\), when \(a = 4\) and \(r = 2\).

```python
# Arithmetic Series
def nthterm(a, d, n):
    term = a + (n - 1) * d
    return(term)
def sumofAP(a, d, n):
    sum, i = 0, 0
    while i < n:
        sum += a
        a = a + d
        i += 1      # i = i + 1.
    return sum
a, d, n = 3, 6, 20
print("The", n, "th", "term is", nthterm(a, d, n))
print("The sum of the", n, "terms is", sumofAP(a, d, n))
# Geometric Series, given a=4 and r=2.
print("'G(30) = ", 4 * 2**29)
print("'S(30) = ", 4 * (2**30 - 1) / (2 - 1))
```

### Solutions:

(a) \(a_{20} = 117, S_{20} = 1200\); (b) \(g_{30} = 2147483648, S_{30} = 4294967292.\)

### 24. Functions: Given that \(f(x) = 1 - x^2\), determine:

- (a) \(f(2)\);
- (b) \(f(f(f(x)))\).

```python
from sympy import expand, Symbol
x = Symbol("x")
def f(x):
    return(1 - x**2)
print("f(x) = ", f(x))
print("f(2) = ", f(2))
print("f(f(f(f(x)))) = ", expand(f(f(f(f(x))))))
```

### Solutions:

(a) f(2) = -3; (b) f(f(f(f(x)))) = -x^8 + 4x^6 - 4x^4 + 1.

### 25. Differentiation: Given that \(f(x) = \frac{x}{\sqrt{2x-1}}\), determine \(\frac{df}{dx}|_{x=5}\).

```python
from sympy import diff, sqrt, Symbol
x = Symbol("x")
df = diff(x / sqrt(2 * x - 1), x)
print("df/dx = ", df)
dfx = df.subs(x, 5)
print("Gradient at x = 5 is", dfx)
```

### Solutions:

(a) \(\frac{df}{dx} = -\frac{x}{(2x-1)^{3/2}} + \frac{1}{\sqrt{2x-1}}\); (b) \(\frac{df}{dx}|_{x=5} = \frac{4}{27}\).

### 26. Trigonometric Functions:

(a) Plot the curve \(\sec(t) = \frac{1}{\cos(t)}\). See Figure 5.2.
(b) Solve the trigonometric equation, \(2 \cos(x) + 5 \sin(x) = 3\).

```python
# Part (a).
import numpy as np
import matplotlib.pyplot as plt
t = np.linspace(-2 * np.pi, 2 * np.pi, 1000)
plt.axis([-2 * np.pi, 2 * np.pi, -10, 10])
plt.plot(t, 1 / np.cos(t))
plt.xlabel("t")
plt.ylabel("sec(t)")
plt.show()
```

```python
# Part (b).
from sympy import *
x = Symbol("x")
solve(2 * cos(x) + 5 * sin(x) - 3)
```

### Solutions:

(b) [2 * atan(1 - 2 * sqrt(5)/5), 2 * atan(2 * sqrt(5)/5 + 1)].

### 27. Algebra:

(a) Split \(\frac{(2x+3)}{(x-2)(x-3)(x-4)}\) into partial fractions;
(b) Determine the \(\mathcal{O}(x^{10})\) Taylor series expansion of \(\frac{1}{2-x}\), at \(x = 0\);

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_85_0.png)

```python
from sympy import *
x = Symbol("x")
apart((2 * x + 3) / ((x - 2) * (x - 3) * (x - 4)))
```

```python
x = Symbol("x")
Taylor_series = series(1 / (2 - x) , x , 0 , 10)
print("The Taylor series of 1/(2-x) is ", Taylor_series)
```

### Solutions:

- (a) 2/(x-2) - 9/(x-3) + 11/(x-4);
- (b) 1/2 + x/4 + x^2/8 + x^3/16 + x^4/32 + x^5/64 + x^6/128 + x^7/256 + x^8/512 + x^9/1024 + O(x^10).

### 28. Trigonometric Identities: See Figure 5.3. Show that the curves f(t) = √2cos(t) + sin(t) and g(t) = √3cos(t - α), are equivalent, where α = tan⁻¹(1/√2).

```python
import numpy as np
from sympy import sqrt
from math import atan
import matplotlib.pyplot as plt
alpha = atan(1/sqrt(2))
t = np.linspace(-2 * np.pi, 2 * np.pi, 100)
plt.plot(t, sqrt(2) * np.cos(t) + np.sin(t), "r-", linewidth = 10)
plt.plot(t, sqrt(3) * np.cos(t - alpha), "b-", linewidth = 4)
plt.xlabel("t")
plt.ylabel("f(t)")
plt.show()
```

### 29. Further Differentiation: The rules of differentiation at A-Level are:

Product rule:

$$ \frac{d}{dx}(uv) = u \frac{dv}{dx} + v \frac{du}{dx}. $$

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_86_0.png)

Figure 5.3 A graph of f(t), red curve, and g(t), blue curve.

Chain rule:

\(\frac{d}{dx}(g(u(x))) = \frac{dg}{du}\frac{du}{dx}\)

Quotient rule:

\(\frac{d}{dx} \left( \frac{u}{v} \right) = \frac{vdu - udv}{v^2}\)

Differentiate:

- (a) \(f(x) = 3x^2 e^{-3x}\),
- (b) \(g(x) = \cos(3x^3 - x)\);
- (c) \(h(x) = \frac{3\sin(x)}{\ln(7x)}\).

```python
from sympy import diff, exp, log, sin, cos, Symbol
x = Symbol("x")
print("df = ", diff(3 * x**2 * exp(-3 * x) , x))
print("dg = ", diff(cos(3 * x**3 - x) , x))
print("dh = ", diff(3 * sin(x) / log(7 * x) , x))
```

### Solutions:

(a) \(df = -9x^2 e^{-3x} + 6x e^{-3x}\); (b) \(dg = -(9x^2 - 1) \sin(3x^3 - x)\); (c) \(dh = \frac{3\cos(x)}{\ln(7x)} - \frac{3\sin(x)}{x(\ln(7x))^2}\).

### 30. Further Integration: The rules of integration at A-Level are:

Substitution:

\(\int f(u(x))u'(x)dx = \int f(u)du.\)

By parts:

\(\int udv = uv - \int vdu.\)

Integrate:

- (a) \( I_1 = \int (2x^3 + 1)^7 x^2 dx \);
- (b) \( I_2 = \int x \cos(3x) dx \).

```python
from sympy import *
x = Symbol("x")
I_1 = integrate((2 * x**3 + 1)**7 * x**2, x)

print("I_1=", I_1, "+ c")
I_2 = integrate(x * cos(3 * x), x)
print("I_2=", I_2, "+ k")
```

### Solutions:

(a) \( I_1 = \frac{16}{3}x^{24} + \frac{64}{3}x^{21} + \frac{112}{3}x^{18} + \frac{112}{3}x^{15} + \frac{70}{3}x^{12} + \frac{28}{3}x^9 + \frac{7}{3}x^6 + \frac{1}{3}x^3 + c \); (b) \( I_2 = \frac{x\sin(3x)}{3} + \frac{\cos(3x)}{9} + k \).

### 31. Parametric Equations: See Figure 5.4. Plot the parametric curve defined by the equations, \( x(t) = 1 - \cos(t), y(t) = \sin(2t) \), for \( 0 \le t \le 2\pi \).

```python
import numpy as np
import matplotlib.pyplot as plt
t = np.linspace(0, 2 * np.pi, 100)
x = 1 - np.cos(t)
y = np.sin(2 * t)
plt.plot(x, y)
plt.xlabel("x")
plt.ylabel("y")
plt.show()
```

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_87_0.png)

Figure 5.4 A parametric curve.
