```
>||Literate script continued (Page 2)

constrain real number to an acceptable integer range

>constrain :: num->[num],num)->[num]
>constrain k (rlist,u)
>   = map (xconstruct k u) rlist
>   where
>     xconstruct k u r = 1 + entier ((r / u) * k)

the function could be used in the following manner:
(constrain 3) (snd (randomize 50 1.1))
This creates a list of 50 random numbers,
in the range 0 to 3, with an initial seed of 1.1
```

# Type expressions

Note that type expressions may *not* appear inside **where** blocks. Thus, in the above example, it is unfortunately not possible to specify the type of the function `genlist`.

# 5.3 List comprehensions

This section presents another method of restricting the scope of identifiers; the "list comprehension" facility which is a way to specify the elements of a list through calculation (*intensionally*), rather than by explicitly stating each element (*extensionally*).⁶

# Simple list comprehension definition and usage

The template for a simple list comprehension consists of an *expression* which is used to calculate the components of the resultant list, together with an *iterative construct* which defines successive values for a local *identifier* by providing these values as a list. The local identifier is only in scope in the *expression* (it is *encapsulated*); for each successive value of the local identifier, the expression is recalculated to provide a new component of the resultant list:

```
[expression | identifier <- value_list]
```

⁶In this respect, it is similar to the "dotdot" notation shown in Chapter 3.