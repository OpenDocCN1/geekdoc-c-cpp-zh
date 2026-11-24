Cross out the old values and write the new ones under the old ones.

```
n = 1729
total = 0
while n > 0 :
    digit = n % 10
    total = total + digit
    n = n // 10
print(total)
```

| n | total | digit |
|---|---|---|
| 1729 | 0 | |
| 172 | 9 | 9 |

Now check the loop condition again.

```
n = 1729
total = 0
while n > 0 :
    digit = n % 10
    total = total + digit
    n = n // 10
print(total)
```

Because n is still greater than zero, repeat the loop. Now digit becomes 2, total is set to 9 + 2 = 11, and n is set to 17.

| n | total | digit |
|---|---|---|
| 1729 | 0 | |
| 172 | 9 | 9 |
| 17 | 11 | 2 |

Repeat the loop once again, setting digit to 7, total to 11 + 7 = 18, and n to 1.

| n | total | digit |
|---|---|---|
| 1729 | 0 | |
| 172 | 9 | 9 |
| 17 | 11 | 2 |
| 1 | 18 | 7 |

Enter the loop for one last time. Now digit is set to 1, total to 19, and n becomes zero.

| n | total | digit |
|---|---|---|
| 1729 | 0 | |
| 172 | 9 | 9 |
| 17 | 11 | 2 |
| 1 | 18 | 7 |
| X | 18 | X |
| 0 | 19 | 1 |