```
euros2dollars =
  \e:EuroAmount.
  case e of <=x> =>
    <dollars = timesFloat x 0.883> as DollarAmount;
```

+   > euros2dollars : EuroAmount -> DollarAmount

Now the typechecker can track the currencies used in our calculations and remind us how to interpret the final results:

```
mybankbalance = <dollars=39.50> as DollarAmount;
euros2dollars (dollars2euros mybankbalance);
```

+   > <dollars=39.49900125> as DollarAmount : DollarAmount

Moreover, if we write a nonsensical double-conversion, the types will fail to match and our program will (correctly) be rejected:

```
dollars2euros (dollars2euros mybankbalance);
```

+   > Error: parameter type mismatch

# Variants vs. Datatypes

A variant type T of the form <l1;T1...ln,tn> is roughly analogous to the ML datatype defined by:

```
type T = l1 of T1
       | l2 of T2
       | ...
       | ln of Tn
```

But there are several differences worth noticing.

+   1. One trivial but potentially confusing point is that the capitalization conventions for identifiers that we are assuming here are different from those of OCaml. In OCaml, types must begin with lowercase letters and datatype constructors (labels, in our terminology) with capital letters, so, strictly speaking, the datatype declaration above should be written like this:

```
type T = L1 of t1 | ... | Ln of tn
```

7. This section uses OCaml's concrete syntax for datatypes, for consistency with implementation chapters elsewhere in the book, but they originated in early dialects of ML and can be found, in essentially the same form, in Standard ML as well as in ML relatives such as Haskell. Datatypes and pattern matching are arguably one of the most useful advantages of these languages for day to day programming.