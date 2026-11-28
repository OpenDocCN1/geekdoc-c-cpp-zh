```
char ca[3],*cp;
int ia[3],*ip;
cp=&(ca[0]);
ip=&(ia[0]);
```

The memory map for this code may be written as:

| Label | Address | Value |
|---|---|---|
| ca[0] | 400 | |
| ca[1] | 401 | |
| ca[2] | 402 | |
| cp | 403-406 | 400 |
| ia[0] | 407-410 | |
| ia[1] | 411-414 | |
| ia[2] | 415-418 | |
| ip | 419-422 | 407 |

Now consider the following lines of code involving pointer arithmetic:

```
*(cp+2)=8; /* cp + 2 what? */
*(ip+2)=33; /* ip + 2 what? */
```

In each line of code, the * symbol indicates that a value is to be placed at the given address. But at what address? In the first line, we have the value of "cp+2" as the address. The value of cp is 400. Adding 2 gives an address of 402. Looking at the memory map, the variable ca[2] resides at that address, so this seems to make sense. Now consider the second line, where we have the value of "ip+2" as the address. The value of ip is 407. Adding 2 gives an address of 409, which is the midpoint of the variable ia[0]. This does not make sense.
Pointer arithmetic uses the units of the type of variable "pointed to." Those units are set during the variable declaration. Since cp is a pointer to char, its units are 1-byte increments. Since ip is a pointer to int, its units are 4-byte increments. Using the correct units, we can determine that:

```
cp2 = cp2 (1 byte units) = 400+2 = 402
ip2 = ip2 (4 byte units) = 407+8 = 415
```

The resulting memory map may be written as follows: