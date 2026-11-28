# Table 13.1 Derivatives of basic functions and combinations of functions

| Formula | Formula |
| :--- | :--- |
| \(\frac{d}{dx} c = 0\) | \(\frac{d(u^n)}{dx} = n u^{n-1} \frac{du}{dx}\) |
| \(\frac{d}{dx} x = 1\) | \(\frac{d(\sin u)}{dx} = \cos u \frac{du}{dx}\) |
| \(\frac{d(u-v)}{dx} = \frac{du}{dx} - \frac{dv}{dx}\) | \(\frac{d(\cos u)}{dx} = -\sin u \frac{du}{dx}\) |
| \(\frac{d(u+v)}{dx} = \frac{du}{dx} + \frac{dv}{dx}\) | \(\frac{d(e^u)}{dx} = e^u \frac{du}{dx}\) |
| \(\frac{d(uv)}{dx} = u \frac{dv}{dx} + v \frac{du}{dx}\) | \(\frac{d(u^v)}{dx} = v u^{v-1} \frac{du}{dx} + u^v + u^v \frac{dv}{dx} \ln u\) |
| \(\frac{d(cu)}{dx} = c \frac{du}{dx}\) | \(\frac{d(\ln u)}{dx} = \frac{1}{u} \frac{du}{dx}\) |
| \(\frac{d(\frac{u}{v})}{dx} = \frac{v \frac{du}{dx} - u \frac{dv}{dx}}{v^2}\) | \(\frac{d(a^u)}{dx} = a^u \frac{du}{dx} \ln a\) |
| \(\frac{d(\sin^{-1} u)}{dx} = \frac{\frac{du}{dx}}{\sqrt{1-u^2}}\) | \(\frac{d(\cos^{-1} u)}{dx} = -\frac{\frac{du}{dx}}{\sqrt{1-u^2}}\) |

combinations of functions. Although this table is by no means complete, it includes the necessary information for our little programming project. For a complete list of all (?) possible cases, one should consult any standard calculus textbook (for example, see [67]).

Let us define a function that can compute the derivative of a given function:

```
def D(G: Expr) => Expr = g match {
  case Num(_) => Num(0)
  case Chi => Num(1)
  case UnOp("-", u) => UnOp("-", D(u))
  case BinOp("+", u, v) => BinOp("+", D(u), D(v))
  case BinOp("*", u, v) => BinOp("+", BinOp("*", u, D(v)), BinOp("*", D(u), v))
  ...
  case Fun("sin", u) => BinOp("*", Fun("cos", u), D(u))
  case Fun("cos", u) => BinOp("*", UnOp("-", Fun("sin", u)), D(u))
```