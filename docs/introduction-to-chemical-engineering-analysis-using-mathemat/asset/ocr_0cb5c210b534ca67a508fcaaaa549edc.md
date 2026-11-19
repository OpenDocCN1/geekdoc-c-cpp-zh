| t | Measurement |
|---|---|
| 0 | 10 |
| 2 | 8.2 |
| 4 | 6.7 |
| 6 | 5.5 |
| 8 | 4.5 |
| 10 | 3.7 |
| 12 | 3. |
| 14 | 2.5 |
| 16 | 2. |
| 20 | 1.4 |
| 24 | 0.9 |
| 28 | 0.6 |
| 32 | 0.4 |
| 36 | 0.3 |
| 40 | 0.2 |
| 44 | 0.1 |
| 50 | 0.1 |

Firstly, we write a vector of time values (tim1) at which measurements we made and we do the same with the dependent variable values (dat1) and we input these:

```
tim1 = {0, 2, 4, 6, 8, 10, 12, 14, 16, 20, 24, 28, 32, 36, 40, 44, 50}
```

```
(* Assign time values to tim1 *)
```

```
{0, 2, 4, 6, 8, 10, 12, 14, 16, 20, 24, 28, 32, 36, 40, 44, 50}
```

```
dat1 = {10, 8.2, 6.7, 5.5, 4.5, 3.7, 3.0, 2.5, 2.0, 1.4, 0.9, 0.6, 0.4, 0.3, 0.2, 0.1, 0.1}
```

```
(* Assign measured values to dat1 *)
```

```
{10, 8.2, 6.7, 5.5, 4.5, 3.7, 3., 2.5, 2., 1.4, 0.9, 0.6, 0.4, 0.3, 0.2, 0.1, 0.1}
```

To plot these we must join these into pairs of x,y values, so that they can be plotted by ListPlot. To do this we will use three commands interactively, they are Join, Partition and Transpose. Here is how it is done in stepwise fashion. First we join the two sets of values into one new list.

```
Join[tim1, dat1]
```