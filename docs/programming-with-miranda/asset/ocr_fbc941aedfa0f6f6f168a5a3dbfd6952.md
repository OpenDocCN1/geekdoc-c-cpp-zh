```
get_nth any [] = error "get_nth"
get_nth 1 (front : any) = front
get_nth n (front : rest) = get_nth (n - 1) rest
```

The type indication is new:

```
Miranda get_nth ::
num->[*]->*>
```

This is different from previous responses for function definition, which had a single arrow in the type. In the curried definition shown above, there are two arrows which implies that two functions have been defined. These type arrows always associate to the right,² so that an equivalent type response is:

```
num->([*]->*>)
```

This illustrates that get_nth is a function which has a number source type and generates an intermediate result which is itself a function; this second, but anonymous, function translates a polytype list into a polytype.

The presence of multiple arrows in the type indicates that get_nth is a curried function. This curried version of get_nth may now be applied to two arguments, without using tuple brackets, giving the desired result:

```
Miranda get_nth 2 ["a","bb","ccc"]
bb
```

In practice, any uncurried function could have been defined in a curried manner, regardless of the number of components in its argument. From now on most functions will be presented in a curried form.

# 4.1.1 Partially applied functions

Although currying allows a simpler syntax, its real advantage is that it provides the facility to define functions that can be partially applied. This is useful because it enables the creation of new functions as specializations of existing functions. For instance, the function get_nth may be used with just one argument to give rise to new functions:

```
get_second = get_nth 2
get_fifth = get_nth 5
```

```
Miranda get_second ::
[*]->*>
```