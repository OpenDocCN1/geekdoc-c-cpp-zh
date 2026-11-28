| Address label(s) | Label(s) | Address | Value |
| :--- | :--- | :--- | :--- |
| | boss boss.age | 400–403 | 80 |
| | boss.ppg | 404–407 | 0.1 |
| boss.title.first | boss.title.first[0] | 408 | 'D' |
| | boss.title.first[1] | 409 | 'e' |
| | boss.title.first[2] | 410 | 'a' |
| | boss.title.first[3] | 411 | 'm' |
| | boss.title.first[4] | 412 | '\0' |
| | boss.title.first[5]–[31] | 413–439 | |
| boss.title.last | boss.title.last[0] | 440 | 'S' |
| | boss.title.last[1] | 441 | 'm' |
| | boss.title.last[2] | 442 | 'i' |
| | boss.title.last[3] | 443 | 't' |
| | boss.title.last[4] | 444 | 'h' |
| | boss.title.last[5] | 445 | '\0' |
| | boss.title.last[6]–[31] | 446–471 | |

The label boss is a name for a struct person (72 bytes), while the label boss .title is a name for a struct name (64 bytes). The other nested structure names, boss.title.first and boss.title.last, are address labels for arrays of char, referring to addresses 408 and 440, respectively.

# ## 4.4.4 Pointers and Structures

The address of a structure variable can be stored in a pointer variable, just like the address of any other type of variable. For example:

```
struct fraction {
    int x;
    int y;
}

struct fraction f[3], *g;
f[0].x=3;
f[0].y=7;
g=&(f[0]);
g++;
```

The memory map for this code may be written as: