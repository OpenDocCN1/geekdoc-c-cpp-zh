One issue with the shapes option in ggplot () is that we are limited to only six types of shapes.

So, using the default settings, our third variable can have at most six categories. We can add more than six shapes by adding the `scale_shape_manual ()` function to the `ggplot ()` code.

Let's look at an example of how to do this. We will use the variable `health_board`, which represents the 14 different health boards of Scotland, as our third variable. Let's look what happens if we just use the default coding.

```
x11 ()
ggplot (data=simd) +
geom_point(mapping=aes (x=pct_employment_deprived,y=pct_depress,
shape=health_board), position="jitter")
```

Warning: The shape palette can deal with a maximum of 6 discrete values because more than 6 becomes difficult to discriminate; you have 14. Consider specifying shapes manually if you must have them.

Warning: Removed 4478 rows containing missing values (geom_point).

![](bbox=[0.15, 0.44, 0.75, 0.72])

Note the warning that is given indicating that using more than six symbols is ill-advised; thus, only six shapes are plotted. Only the first six health boards have symbols, while the rest are blank. To include more shapes, we need to do it manually.

R has 25 different symbol options we can use for plotting; google for the list and which numbers correspond to which symbol. Unless we have a particular preference, we can simply make use of the first 14 symbols for our plot. We will add the `scale_shape_manual ()` function to our ggplot () and include values=0:13 in the `scale_shape_manual ()` argument.

```
x11 ()
ggplot (data=simd) +
geom_point (mapping=aes (x=pct_employment_deprived, y=pct_depress,
```