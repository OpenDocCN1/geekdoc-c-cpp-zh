# TABLE 15.4: After printing 1 + 1 + 1 + 1, the top frame is popped. Each element in the array (in heap memory) stores 1.

| Frame | Symbol | Address | Value | Symbol | Address | Value |
|---|---|---|---|---|---|---|
| partition | val | 524 | → 2 | | | |
| | left | 520 | 1 | | | |
| | ind | 516 | 3 | | | |
| | arr | 508 | A10000 | | | |
| | RL | 500 | RL1 | | | |
| partition | val | 424 | 1 | | | |
| | left | 420 | 1 | | | |
| | ind | 416 | 2 | | | |
| | arr | 408 | A10000 | | | |
| | RL | 400 | RL1 | | | |
| partition | val | 324 | 1 | | | |
| | left | 320 | 3 | | | |
| | ind | 316 | 1 | | | |
| | arr | 308 | A10000 | | | |
| | RL | 300 | RL1 | | | |
| partition | val | 224 | 1 | arr[3] | 10012 | 1 |
| | left | 220 | 4 | arr[2] | 10008 | 1 |
| | ind | 216 | 0 | arr[1] | 10004 | 1 |
| | arr | 208 | A10000 | arr[0] | 10000 | 1 |
| | RL | 200 | RL2 | | | |
| main | arr | 104 | 10000 | | | |
| | n | 100 | 4 | | | |

Stack Memory.

```
void f1()
{
f2();
}
```

Figure 15.1 (b) shows the calling relations:

```
void f1()
{
f2();
f3();
}
```

The third example is shown in Figure 15.1(c).

```
1 void f1()
2 {
3 f2();
4 f3();
5 }
6 void f2()
7 {
8 f3();
9 }
```