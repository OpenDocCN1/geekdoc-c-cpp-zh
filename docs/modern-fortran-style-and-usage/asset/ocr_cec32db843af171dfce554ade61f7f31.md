is available in texts and papers than can be presented here. An excellent introduction to floating-point arithmetic and its issues is Reference 25.

# 171. Never write code depending upon floating-point equality.

Because floating-point numbers cannot always exactly represent a value, you should not use them in relational expressions where the operator is the exact equality (==). At its simplest, this means you should not write code like this:

```
real :: a, b

test.number : if ( a == b ) then
...
end if test_number
```

Given that for any particular real kind there are a fixed number of floating-point values that can be represented exactly, the chance of two numbers having exactly the same value is small.

The test statement should be written

```
if (abs (a-b) < epsilon) then
```

where epsilon is a very small, user-provided, number. The code for function Near0.dp in the next listing shows the use of intrinsic functions to approach zero when the user does not provide a value for epsilon . Using it, the test statement would be written:

```
if ( Near0.dp (abs (a-b))) then
```

This is a situation in your application where you need to determine if one floating-point value is essentially the same as another, acknowledging the fact that they most likely will not be exactly the same. You wish to know if a number is essentially zero. Instead of testing for an exact comparison, you can use the code in the function Near0.dp shown here:

# Listing 13.1: Function Near0.dp

```
module Kinds_mod
implicit none

integer , parameter ::
DP = selected_real_kind (15 , 307)
real (DP), parameter :: TINY_DP = tiny (1.0_DP) , &
TINY_FACTOR = 5.0
end module Kinds_mod

elemental function Near0.dp (test_number , epsilon ) &
result (return_value)
```