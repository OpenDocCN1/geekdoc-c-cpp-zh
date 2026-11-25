The call Open_polyline::draw_lines() takes care of the lines, so we just have to deal with the "marks". We supply the marks as a string of characters and use them in order: the mark[i]::mark_size() selects the character to be used next by cycling through the characters supplied when the Marked_polyline was created. The ".." is the modulo (remainder) operator. This draw_lines() uses a little helper function draw_mark() to actually output a letter at a given point:

```
void draw_mark(Point xy, char c)
{
    constexpr int dx = 4;
    constexpr int dy = 4;

    string m(1, c); // string holding the single char c
    fl_draw(m.c_str(), xy.x - dx, xy.y + dy);
}
```

The dx and dy constants are used to center the letter over the point. The string m is constructed to contain the single character c.

The constructor that takes an initializer list simply forwards the list Open_polyline's initializer-list constructor:

```
Marked_polyline(const string& m, initializer_list<Point> lst)
    : Open_polyline(lst),
      mark(m)
{
    if (m == "") mark = "*";
}
```

The test for the empty string is needed to avoid draw_lines() trying to access a character that isn't there.

Given the constructor that takes an initializer list, we can abbreviate the example to

```
Marked_polyline mp1 ("1234", {(100, 100), (150, 100), (150, 200), (250, 250), (300, 200)});
```

# 13.15 Marks

Sometimes, we want to display marks without lines connecting them. We provide the class Marks for that. For example, we can mark the four points we have used for our various examples without connecting them with lines:

```
Marks pp ("x", {(100,100), (150,200), (250,250), (300,200)});
```