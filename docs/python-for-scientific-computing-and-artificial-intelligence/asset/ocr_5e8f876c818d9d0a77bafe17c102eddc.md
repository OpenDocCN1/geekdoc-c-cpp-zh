# # Solving First and Second Order ODEs

```
Solve the 1st order ODE:
$\frac{dx}{dt}+x=1$
Solve the 2nd order ODE:
$\frac{d^2y}{dt^2}+\frac{dy}{dt}+y=e^t$

Solve the 1st order ODE:
\(\frac{dx}{dt} + x = 1\)
Solve the 2nd order ODE:
\(\frac{d^2y}{dt^2} + \frac{dy}{dt} + y = e^t\)
```

```
# Solve the 1st order ODE.
from sympy import *
t = symbols('t')
x = symbols('x', cls = Function)
ODE1 = Eq(x(t).diff(t) , 1 - x(t)) # dx/dt=1-x.
sol1 = dsolve(ODE1 , x(t))
print(sol1)
```

Eq(x(t), C1*exp(-t) + 1)

```
# Solve the 2nd order ODE.
y = symbols('y', cls = Function)
ODE2 = Eq(y(t).diff(t,t) + y(t).diff(t) + y(t), exp(t))
sol2 = dsolve(ODE2 , y(t))
print(sol2)
```

Eq(y(t), (C1*sin(sqrt(3)*t/2) + C2*cos(sqrt(3)*t/2))*exp(-t/2) + exp(t)/3)

Figure 3.4 Inserting equations using LaTeX and Markdown (top cell). Cells labelled In [1]: and In [2]: are Code cells using Python to solve simple ODEs analytically.

is

\(y(t) = C1 \sin \left(\frac{\sqrt{3}t}{2}\right) + C2 \cos \left(\frac{\sqrt{3}t}{2}\right) e^{-\frac{t}{2}} + \frac{e^t}{3}\)

where C1 and C2 are constants.

Many more differential equations will be discussed in the second section of the book when modeling real-world systems. Unfortunately, many of these systems do not have nice analytical solutions and numerical methods must be adopted to make any progress.

LaTeX is a document preparation system for high-quality typesetting. I recommend learning LaTeX through Overleaf, an online LaTeX editor:

https://www.overleaf.com.

You have to register to use Overleaf, but there is no installation. There are hundreds of LaTeX templates, for example, assignments, CVs, resumes, journal papers, letters, presentations and theses. Table 3.1 lists some popular LaTeX symbols used