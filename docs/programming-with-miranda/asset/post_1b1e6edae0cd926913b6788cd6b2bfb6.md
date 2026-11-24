
oklength :: [*] -> num -> num -> bool
oklength s lowerbound upperbound
= slen >= lowerbound & slen <= upperbound
where slen = # s

The new version is not only easier to read, but will execute more efficiently, since the common subexpression will only be evaluated once. The advantage of this modular approach becomes increasingly apparent as the subexpression occurs more often in the main expression.

## Eliminating unnecessary parameters

The following curried version of the `sublist` function from the `grep` program (shown in Chapter 3) uses an auxiliary function `xsublist`, whose binding is confined to `sublist` but does not carry around the `regexp` parameter on each of its recursive applications. Although `regexp` is free in `xsublist`, it is in scope and hence accessible to `xsublist`:

```
string = [char]
mtype = string
regtype = (mtype, char)
reglist = [regtype]
sublist :: reglist -> string -> bool
sublist regexp line
= (startswith regexp line) \/ xsublist line
where
xsublist []
= False
xsublist (any : lrest)
= (startswith regexp lrest)
\/ (xsublist lrest)
```

This is quite a popular functional programming style because it is generally easier to read functions with less parameters. Unfortunately, this style can be abused. The following definition of `unclearmap` also saves on passing a parameter (`ff`), but may be considered less clear because it is not obvious from where `xmap` expects its list parameter:

4 This beneficial feature is known as sharing and is a form of lazy evaluation, as will be shown in Section 5.4.

```
unclearmap :: (* -> **) -> [*] -> [**]
unclearmap ff
  = xmap
    where xmap [] = []
          xmap (front : rest) = (ff front) : xmap rest
```

A clearer version would include the list parameter. 5

```
clearmap :: (* -> **) -> [*] -> [**]
clearmap ff anylist
  = xmap
    where xmap [] = []
          xmap (front : rest) = (ff front) : xmap rest
```

### 5.2.1 A larger example of where blocks

The following program (adapted from (Park and Miller, 1988)) generates a list of random numbers and illustrates the use of where to provide a local (restricted) environment.

```
|>|Literate script (Page 1 of 2 pages)

Program to generate a list of random real numbers
for systems with 46-bit mantissas, with a function
to constrain the result to integer limits

generate N random numbers
and a new seed from an initial seed

>randomize :: num->num->(num,([num],num))
>randomize n firstseed
>  = error "randomize: negative number", if n < 0
>  = genlist n firstseed [], otherwise
>  where
>    c1 = 16807.0
>    upperbound = 2147483647.0
>    nextseed seed
>      = (c1 * seed) - ( upperbound
>        * (entier ((c1 * seed)/upperbound)) )
>    genlist 0 seed ranlist
>      = (seed, (ranlist,upperbound))
>    genlist n seed ranlist
>      = genlist (n-1) (nextseed seed) (seed:ranlist)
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

### Type expressions

Note that type expressions may *not* appear inside **where** blocks. Thus, in the above example, it is unfortunately not possible to specify the type of the function `genlist`.

## 5.3 List comprehensions

This section presents another method of restricting the scope of identifiers; the "list comprehension" facility which is a way to specify the elements of a list through calculation (*intensionally*), rather than by explicitly stating each element (*extensionally*).⁶ In this respect, it is similar to the "dotdot" notation shown in Chapter 3.

### Simple list comprehension definition and usage

The template for a simple list comprehension consists of an *expression* which is used to calculate the components of the resultant list, together with an *iterative construct* which defines successive values for a local *identifier* by providing these values as a list. The local identifier is only in scope in the *expression* (it is *encapsulated*); for each successive value of the local identifier, the expression is recalculated to provide a new component of the resultant list:

```
[expression | identifier <- value_list]
```

It helps to pronounce the vertical bar as “such that” and the arrow as “is drawn from”. Any expression may occur to the left of the vertical bar. For example:

```
squares3 = [ x * x | x <- [1,2,3]]
```

This reads as:

> “the list of all values x * x
> such that x is drawn from the list [1,2,3]”.

The values for the local identifier are drawn from the valueList in order, from left to right. In this case, initially x gets the value 1 and the first value of the resultant list is calculated as (1 * 1 = 1), then x gets the value 2 and the next element of the result list is calculated as (2 * 2 = 4) and finally x gets the value 3 and the final element is calculated as (3 * 3 = 9). Hence entering squares3 at the Miranda prompt gives the list [1,4,9].

The list comprehension is thus a shorthand for an anonymous function over a list. The above could have been rewritten with a named local function:

```
squares3 = xsquares3 [1,2,3]
where
xsquares [] = []
xsquares (front : rest)
  = (front * front) : xsquares rest
```

The above example can be generalized to give a list of squares for any given number:

```
squaresN n = [ x * x | x <- [1..n]]
```

Inside this list comprehension x is a local identifier and n is free but in scope (because it is bound to the actual parameter for squaresN).

The next example is interesting in that the local identifier is only needed as a dummy to control the iteration; the number of dots is determined by the number of times the expression ‘.’ is recalculated, which is controlled by the number of different values for the local identifier j, which is controlled by the function parameter n.

```
printdots n = [’.’ | j <- [1..n]]
```

The elegance of simple list comprehensions is further demonstrated in the following definition for the higher order function map:

```
map f itemlist = [f item | item <- itemlist]
```

The function map and the simple list comprehension often provide equally concise definitions of the same function and may be used interchangeably, for example:

```
squares3 = [ x ^ 2 | x <- [1,2,3]]
squares3 = map (^ 2) [1,2,3]
```

### General list comprehensions

The template for a general list comprehension is:

```
[expression | qualifiers]
```

A general list comprehension produces the list of all elements given by expression such that the qualifiers hold. There may be many qualifiers; if there are more than one, they must be separated by a semicolon (pronounced “and”). There are two forms of qualifier:

- 1. A generator, which provides successive values for a local identifier (as illustrated in the previous section). Each local identifier is in scope in expression, in the qualifier wherein the identifier is defined, and in all qualifiers to the right of that defining qualifier.
- 2. A filter, which is a Boolean expression to restrict the range of the values given to a local identifier defined in a generator to the left of the filter.

The following examples (the first taken from the Miranda On-line Manual) demonstrate further aspects of list comprehension as a mechanism to create a local environment:

- 1. Multiple qualifiers.
- 2. Multiple local identifiers.
- 3. Recursive list comprehensions.

The function factors shows the use of a qualifier in conjunction with a filter:

```
factors n = [ r | r <- [1..(n div 2)]; n mod r = 0]
```

This can be read as:

> The list of all elements r
> Such that
> r is drawn from the list of integers
> starting at 1 and ending with (n div 2)
> And
> (n mod r) is equal to 0

If n in the above example is 9 then r will be drawn from the list [1,2,3,4], but only those values for which (9 mod r) = 0 will be allowed. Thus, r will take the successive values 1 and 3 and the result will be the list [1,3].

Note that the rules of scope for the local identifier r mean that the qualifiers could not have been written in reverse order. The following examples compare two versions with n set to the value 17:
