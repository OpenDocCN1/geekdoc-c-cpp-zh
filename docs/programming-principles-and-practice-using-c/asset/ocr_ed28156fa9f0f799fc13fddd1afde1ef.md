# 13.5 Line_style

When we draw several lines in a window, we can distinguish them by color, by style, or by both. A line style is the pattern used to outline the line. We can use Line_style like this:

```
grid.set_style(Line_style::dot);
```

This displays the lines in grid as a sequence of dots rather than a solid line:

![](bbox=[0.212, 0.28, 0.79, 0.585])

That “thinned out” the grid a bit, making it more discreet. By adjusting the width (thickness) we can adjust the grid lines to suit our taste and needs.

The Line_style type looks like this:

```
struct Line_style {
    enum Line_style_type {
        solid=FL_SOLID, // -----
        dash=FL_DASH, // - - - -
        dot=FL_DOT, // .......
        dashdot=FL_DASHDOT, // - . - .
        dashdotdot=FL_DASHDOTDOT, // - . . - .
    };
};
Line_style(Line_style_type ss):s(ss), w(0) {
Line_style(Line_style_type lst, int ww):s(lst), w(ww) {
Line_style(int ss):s(ss), w(0) {
```