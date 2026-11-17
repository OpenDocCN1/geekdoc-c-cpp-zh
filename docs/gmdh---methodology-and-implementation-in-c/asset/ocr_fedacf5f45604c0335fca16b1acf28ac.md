There are some initializations such as itr[1] = 1; i = 1.

Loop 1: For l = 0, mn = 2^(l-1) = 1; n1 = 2^l = 2; nz = 2^(l+1) - 1 = 3; j = n1 = 2;

Loop 2:

```
jj = itr[n + l] = itr[1] = 1;
xx = itre[iter[jj]] = itre[3][1] = 1112
itr[2] = itre[iter[jj]]/100 - 10 = itre[3][1]/100 - 10 = (1112/100) - 10 = 1
iz = itre[iter[jj]]/100 = itre[3][1]/100 = (1112/100) = 11
itr[3] = xx - 100 * iz - 10 = 1112 - 100 * 11 - 10 = 2
j = 3 + 2 = 4
```

itr[1, 2, 3] = [1 1 2];

Loop 2 continues if j < nz, otherwise l = l + 1 and Loop 1 continues

iter = iter - 1 = 2

i = i + 1 := 2

mn = 2^(l-1) = 2; n1 = 2^l = 4; nz = 2^(l+1) - 1 = 7; j = n1 = 4

```
jj = itr[n + l] = itr[2] = 1;
xx = itre[iter[jj]] = itre[2][1] = 1213
itr[4] = itre[iter[jj]]/100 - 10 = itre[2][1]/100 - 10 = (1213/100) - 10 = 2
iz = itre[iter[jj]]/100 = itre[2][1]/100 = (1213/100) = 12
itr[5] = xx - 100 * iz - 10 = 1213 - 100 * 12 - 10 = 3
j = 3 + 2 = 6
```

itr[1, 2, 3, 4, 5] = [1 1 2 2 3]

Loop 2 continues if j < nz, otherwise l = l + 1 and Loop 1 continues

(Note: j = 6; nz = 7 therefore, we are still in Loop 2: iter = 2 and i = 2

and previous conditions hold)

mn = 2^(l-1) = 2; n1 = 2^l = 4; nz = 2^(l+1) - 1 = 7; j = n1 = 4

```
jj = itr[n + l] = itr[2] + 1 = itr[3] = 2;
xx = itre[iter[jj]] = itre[2][2] = 1115
itr[4] = itre[iter[jj]]/100 - 10 = itre[2][2]/100 - 10 = (1115/100) - 10 = 1
iz = itre[iter[jj]]/100 = itre[2][2]/100 = (1115/100) = 11
itr[5] = xx - 100 * iz - 10 = 1115 - 100 * 11 - 10 = 5
j = 3 + 2 = 8
```

itr[1, 2, 3, 4, 5, 6, 7] = [1 1 2 2 3 1 5]

Loop 2 continues if j < nz, otherwise l = l + 1 and Loop 1 continues

(Note: j = 8; nz = 7 therefore, control goes to Loop 1 after the following conditions)

iter = iter - 1 = 1

i = i + 1 := 3

mn = 2^(l-1) = 4; n1 = 2^l = 8; nz = 2^(l+1) - 1 = 15; j = n1 = 8