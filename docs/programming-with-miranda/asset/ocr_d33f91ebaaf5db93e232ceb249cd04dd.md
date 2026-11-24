# Solutions for Chapter 7

# Exercise 7.1

Provide function definitions for the nat primitives if a recursive underlying data representation is used as follows: algnat := Zero | Succ algnat.

The solution to this exercise shows that the natural numbers can be modelled using only the constructors Succ and Zero; there is no need for any underlying built-in type. The abstype body provides a sample of the arithmetic and relational operators, as well as makeNat and show interfaces.

```
abstype nat
with
makeNat :: num -> nat
plusNat :: nat -> nat -> nat
timesNat :: nat -> nat -> nat
equalNat :: nat -> nat -> bool
shownat :: nat -> [char]
|| etc
nat_type := Zero | Succ nat_type
nat == nat_type

makeNat x = error "makeNat: non-negative integer expected\n",
    if (x < 0) \/ (~ (integer x))
    = xmakeNat x, otherwise
where
xmakeNat 0 = Zero
xmakeNat x = Succ (xmakeNat (x - 1))

plusNat x Zero = x
plusNat x (Succ y) = plusNat (Succ x) y

timesNat x Zero = Zero
timesNat x (Succ Zero) = x
timesNat x (Succ y) = plusNat x (timesNat x y)

equalNat (Zero) (Zero) = True
equalNat (Succ x) (Succ y) = equalNat x y
equalNat (Succ x) (Zero) = False
equalNat (Zero) (Succ x) = False

shownat Zero = "Zero"
shownat (Succ x) = "(Succ " ++ (shownat x) ++ ")"
```

Note that the definition of plusNat is remarkably similar to the accumulative recursive definition of plus shown in Chapter 2.