Dimensions can be used to verify that the incomplete entries were removed. The result verifies that the data has a consistent format of 116 rows and 2 columns.

```
Dimensions[largeCountriesCellAndInternet]
```

```
{116, 2}
```

In situations where Cases is being used to identify a pattern, the Head function is useful to identify that pattern. Head exposes the underlying symbolic function call that is used to represent an expression. In this case, the first element in the list is a Real number and the second uses Quantity, since the data is unitized.

```
Head[largeCountriesCellAndInternet[[1, 1]]]
```

```
Real
```

```
Head[largeCountriesCellAndInternet[[1, 2]]]
```

```
Quantity
```

> Every Mathematica expression has a head. The head of the expression 26 is Integer, the head of 26.1 is Real, the head of {1, 2, 3} is List and the head of a + b (assuming a and b are both undefined) is Plus. You may remember the use of the commands TreeForm and FullForm from Chapter 6: Fundamentals of the Wolfram Language; these commands are used to examine the underlying symbolic representation of any expression in Mathematica. Head is somewhat similar, only instead of giving the entire symbolic representation, it only returns the outermost command of that symbolic representation.

```
FullForm[{1, 2, 3}]
```

```
List[1, 2, 3]
```