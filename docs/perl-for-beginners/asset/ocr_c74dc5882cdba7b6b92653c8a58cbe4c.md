or it can take fewer - if only the first two arguments are specified, `substr()` will deliver everything from the starting-point onwards:

```
$letters = "abcdefghi";
print substr($letters, 4);
```

```
efghi
```

Related to `substr()` is `index()`, which shows where in a string a substring occurs; provided the substring does occur, `index()` returns the location in the longer string of its first character (starting from zero), if it does not occur `index()` gives -1:

```
$a = "curiosity shop";
print index($a, "y s");
print "\\t";
print index($a, "ys");
print "\\n";
```

```
8 -1
```

A few Perl functions take no arguments at all. The function `rand()` is commonly used with no arguments, to produce a random number between 0 and 1:

```
print rand();
```

```
0.672787631469877
```

- though one can alternatively have the number drawn from the interval between zero and a different upper bound x by supplying x as an argument to the function:

```
print rand(4.5);
```

```
3.874540028261
```

In all Perl has about eighty built-in functions; a reader who looks through the list in a comprehensive Perl manual will probably find some which are specially useful for his particular application area.