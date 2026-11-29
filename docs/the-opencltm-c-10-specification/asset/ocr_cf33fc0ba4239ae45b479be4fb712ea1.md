| Number of components in vector expression | Selector value | Equivalent numerical selector | Number of components in result vector swizzle (swizzle size) |
|---|---|---|---|
| 3 | lo | s01 | 2 |
| 4 | lo | s01 | 2 |
| 8 | lo | s0123 | 4 |
| 16 | lo | s01234567 | 8 |
| 2 | even | s0 | 1 |
| 3 | even | s02 | 2 |
| 4 | even | s02 | 2 |
| 8 | even | s0246 | 4 |
| 16 | even | s02468ace | 8 |
| 2 | odd | s1 | 1 |
| 3 | odd | s1? [3] | 2 |
| 4 | odd | s13 | 2 |
| 8 | odd | s1357 | 4 |
| 16 | odd | s13579bdf | 8 |

```
```
float8 v = float8(1.0f, 2.0f, 3.0f, 4.0f, 5.0f, 6.0f, 7.0f, 8.0f);

auto vv1 = v.hi;   // vv1 = float4(5, 6, 7, 8)
auto vv2 = v.lo;   // vv2 = float4(1, 2, 3, 4)
auto vv3 = v.even; // equivalent of v.s0246; vv3 = float4(1, 3, 5, 7)
auto vv4 = v.odd;  // equivalent of v.s1357; vv4 = float4(2, 4, 6, 8)

auto vv5 = v.odd.even; // vv5 = float2(2, 6)

int3 sv = int3(10, 20, 30);

// ? means undefined value
auto svv1 = sv.hi;  // svv1 = int2(30, ?)
auto svv2 = sv.odd; // svv2 = int2(20, ?)

sv.hi = int2(-123, 456); // write to 4-th channel in sv is discarded;
                         // equivalent of sv.s2 = int2(-123, 456).s0
```
```

7. The value of a swizzle expression E1.E2 is *vector-swizzle*. The expression designates group of components of the object designated by expression E1. Selector E2 specifies which components are designated, how many times and in which order.

Assuming that in the type of a vector expression E1 is cv Tn where T denotes type of components and n their number in vector type, the resulting *vector-swizzle* shall have: