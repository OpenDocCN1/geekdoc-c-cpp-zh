# b

```
{1, 4, 9, 16}
```

We can accomplish this with the Do function also, but it takes more to do it. The command structure to be used is this one

```
b = { } ; Do [ AppendTo[ b, i^2 ], { i, 1, 4 } ] ; b
```

This says define b as a set { } that has no elements, initially, then AppendTo that set the value of i^2, and then repeat this four times with 1, 2, 3, and 4, and finally show b. We put this into action:

```
b=. (* Clear b *)
```

```
b = { }; Do [ AppendTo [ b, i^2 ], { i, 1, 4 } ]; b
```

```
{1, 4, 9, 16}
```

In many cases we want pairs of the number that was the index and the value of the function, dyads. Here we do this with the Table function and with the Do function:

```
Table [ { i, i^2 }, { i, 1, 4 } ]
```

```
(* Table of dyadic pairs *)
```

```
{{1, 1}, {2, 4}, {3, 9}, {4, 16}}
```

```
b=. (* Clear b *)
```

```
t=. (* Clear t *)
```

```
t = {};
```

```
Do [ AppendTo [ t, { i, i^2 } ], { i, 1, 4 } ];
```

```
t (* Do version for dyadic pairs *)
```

```
{{1, 1}, {2, 4}, {3, 9}, {4, 16}}
```

Without seeing the code that underlies the Table function, we can see that because it provides an ordered list output that it embodies the script that we just created for the Do function to also create such a list. Both the Do and the Table are very powerful. The Do function is more versatile and less specific, but it requires writing more code to make it useful. We need to know how to use both of them.