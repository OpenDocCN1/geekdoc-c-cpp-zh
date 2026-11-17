```
Plot[{f[x], {x, -5, 5}]
```

![](bbox=[0.125, 0.145, 0.485, 0.305])

User-defined functions can be operated on by other Wolfram Language commands, so they can be used for integration or differentiation. A previous example showed how free-form input could be used to visualize a curve and its derivative on the same set of axes. Now that the function f[x] is defined, the same visualization for f[x] and f'[x] can be created by placing them in a list and passing them to Plot.

```
Plot[{{f[x], f'[x]}, {x, -5, 5}]
```

![](bbox=[0.125, 0.485, 0.485, 0.635])

Piecewise functions can be defined using the command Piecewise or by using two-dimensional input to typeset a traditional notation for piecewise functions. The simplest way to create a two-dimensional piecewise function is to open the Basic Math Assistant palette, expand the Calculator section and click the Advanced button at the top. A button to create a piecewise function is displayed, and hovering over the button shows a tooltip that displays the keyboard shortcut (Ctrl+Enter) that can be used to add additional rows of conditions.

```
h[x_] := {
2x   x < 0
x^2  0 <= x <= 2
x    x > 2
}
```