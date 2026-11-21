```
y_dist = x_dist
case (SHP.RECTANGLE, SHP.SQUARE) choose.shape
    x_dist = dimensions(1)
    y_dist = dimensions(2)
case default choose.shape
    x_dist = 0.0
    y_dist = 0.0
end select choose.shape
```

# 11. Indent all the code after a named construct so the name stands out.

For short names, maintain the initial construct statement on the same line as
the name and align all other block construct statements with the first letter of
the initial statement:

```
each.pt: do i = 1, max.points
    ...
    if (x <= 0.0) cycle each.pt
    ...
    if (x > x.max) exit each.pt
end do each.pt
```

In order that the indentation not be excessive when using longer names,
consider the block label to be part of the construct:

```
until.converged: do i = 1, max.points
    ...
    if (x <= 0.0) cycle until.converged
    ...
    if (x > x.max) exit until.converged
    ...
end do until.converged
```

# 12. Consider using one indentation for block constructs and a different
one for statement continuation.

You may wish to differentiate between the code contained in block constructs
and continuation lines by using a different number of spaces for each. One
simple rule is that continuation lines are doubly indented, that is, their indenta-
tion is four or six spaces if, respectively, two or three spaces is the regular
indentation. In the following code, two spaces are used for an if-else-end if
block construct and four for a single-line if statement:

```
if ( present ( arg_1 ) ) then
    arg_1.local = arg_1
else
    arg_1.local = DEFAULT.ARG_1
end if
...
```