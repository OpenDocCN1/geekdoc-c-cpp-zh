# Options

One very useful idiom involving variants is *optional values*. For example, an element of the type

```
OptionalNat = <none:Unit, some:Nat>;
```

is either the trivial unit value with the tag none or else a number with the tag some—in other words, the type OptionalNat is isomorphic to Nat extended with an additional distinguished value none. For example, the type

```
Table = Nat->OptionalNat;
```

represents finite mappings from numbers to numbers: the domain of such a mapping is the set of inputs for which the result is <some=n> for some n. The empty table

```
emptyTable = \n:Nat. <none=unit> as OptionalNat;
```

+   > emptyTable : Table

is a constant function that returns none for every input. The constructor

```
extendTable =
\t:Table. \m:Nat. \n:Nat.
\n:Nat.
if equal m n then <some=v> as OptionalNat
else t n;
```

+   > extendTable : Table -> Nat -> Nat -> Table

takes a table and adds (or overwrites) an entry mapping the input m to the output <some=v>. (The equal function is defined in the solution to Exercise 11.11.1 on page 510.)

We can use the result that we get back from a Table lookup by wrapping a case around it. For example, if t is our table and we want to look up its entry for 5, we might write

```
x = case t(5) of
<none=u => 999
| <some=v> => v;
```

providing 999 as the default value of x in case t is undefined on 5.

Many languages provide built-in support for options. OCaml, for example, predefines a type constructor option, and many functions in typical OCaml programs yield options. Also, the null value in languages like C, C++, and Java is actually an option in disguise. A variable of type T in these languages (where T is a “reference type”—i.e., something allocated in the heap)