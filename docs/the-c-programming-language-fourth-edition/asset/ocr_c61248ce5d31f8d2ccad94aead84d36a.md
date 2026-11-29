```
va2=va.apply(f)
```

Apply f: the value of each element va2[i] is va[f(i)]

```
va.resize e(n,t)
```

Make va a vallarray with n elements with the value t va.resize e(n)

```
va.resize e(n,T{})
```

There is no range checking: the effect of using a function that tries to access an element of an empty valarray is undefined.

Note that resize() does not retain any old values.

# valarray<T> Operations (§iso.26.6.2.6, §iso.26.6.2.7)

v or v2, but not both, can be a scalar; for arithmetic operations, the result is a valarray<T> swap(va,va2) va.swap(va2)

```
va3=va@va2
```

Perform @ on elements of va and va2, yielding va3;

@ can be +, -, *, /, %, &, |, ^, <<, >>, &&, , ||

```
vb=v@v2
```

Perform @ on elements of v and v2 ,yielding a valarray<bool> ;

@ can be ==, !=, <, <=, >, >=

```
v2=@(v)
```

Perform @() on elements of v, yielding v2;

@ can be abs, acos, asin, atan, cos, cosh, exp, log, log10

```
v3=atan2(v,v2)
```