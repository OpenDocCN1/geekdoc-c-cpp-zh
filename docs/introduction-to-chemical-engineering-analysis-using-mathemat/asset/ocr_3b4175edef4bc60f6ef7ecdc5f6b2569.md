```
0.912945
-0.766026
0.372557
```

Now we compute sincos within the Table function with a and b once again fixed, but letting x and y vary from 0 to 2. The default increment is 1. Hence, this will produce three values for each of the three x values giving us nine in total. These will be groups into three groups of three values inside one list of the form { { a1, a2, a3 }, { b1, b2, b3 }, { c1 , c2, c3 } }. Here is that result:

```
a = 10; (* Set parameter *)
```

```
b = 10; (* Set parameter *)
```

```
Table[sincos[{a, b, x, y}], {x, 0, 2}, {y, 0, 2}]
```

```
(* Table of values of sincos *)
```

```
{{0., 0., 0.}, {-0.544021, 0.456473, -0.222005}, {0.912945, -0.766026, 0.372557}}
```

The first output group within the overall list is { 0, 0, 0 }, which is the result when x is 0 and y is 0, 1, and 2. Then, when x is 1, and y is 0, 1, 2 the result is { -0.544021, 0.456473, -0.222005 } and finally with x equals 2, the result is as we computed before, namely { 0.912945, -0.766026, 0.372557 }. We could do the calculation over the same ranges by nesting one Table function varying over x within one varying over y.

```
a = 10; (* Set parameter *)
```

```
b = 10; (* Set parameter *)
```

```
Table[
Table[sincos[{a, b, x, y}], {x, 0, 2}],
{y, 0, 2}]
```

```
(* Table embedded in a Table *)
```

```
{{0., -0.544021, 0.912945}, {0., 0.456473, -0.766026}, {0., -0.222005, 0.372557}}
```