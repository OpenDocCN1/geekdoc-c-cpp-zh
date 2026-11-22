# SymPy

SymPy is an open source library for symbolic mathematics. Its goal is to be a full-featured *computer algebra system (CAS)*.

Whereas most computer algebra systems invent their own language, SymPy is written and executed in Python. This makes it easier for those familiar with Python to use it. It also allows you to use it as a library. So, in addition to using SymPy in an interactive environment, you can import it into your own Python application, where you can automate or extend it.

SymPy gives you the ability to do all sorts of computations symbolically. It can simplify expressions; compute derivatives, integrals, and limits; solve equations; work with matrices; and more. It includes packages for plotting, printing (including pretty printed output of math formulas or LaTeX), code generation, physics, statistics, combinatorics, number theory, geometry, logic, and more.

A simple way to appreciate SymPy is to consider the irrational number √8, calculated with Python's basic math library:

```
```python
In [1]: import math
In [2]: math.sqrt(8)
Out[2]: 2.8284271247461903
```
```

The output is a truncated numeric answer, as √8 can't be represented by a finite number. With SymPy, the square roots of numbers that are not perfect squares are left unevaluated by default; thus, the symbolic results are symbolically simplified by default (as 2 × √2):

```
```python
In [2]: import sympy
...: sympy.pprint(sympy.sqrt(8))
Out[2]: 2*√2
```
```

As stated previously, SymPy includes lots of useful methods, such as for solving equations. For example, to solve x² - 2 = 0

```
```python
In [3]: import sympy
In [4]: x = sympy.symbols('x')
In [5]: sympy.pprint(sympy.solve(x**2 - 2, x))
[-√2, √2]
```
```

SymPy conveniently comes with its own plotting modules:

```
```python
In [6]: from sympy import symbols, cos
...: from sympy.plotting import plot3d
In [7]: x, y = symbols('x y')
In [8]: plot3d(cos(x * 2) * cos(y * 4) - (y / 4), (x, -1, 1), (y, -1, 1))
```
```