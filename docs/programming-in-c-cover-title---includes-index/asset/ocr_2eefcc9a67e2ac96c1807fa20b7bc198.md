```
{
case 1:
{
int j=2;
printf("The value of j in case 1 is %d\n",j);
}
case 2:
printf("The value of j in case 2 is %d\n",j);
}
```

No, the given piece of code does not yet compile successfully. The given piece of code on compilation gives 'Undefined symbol 'j' in function main' error. This error is due to the fact that the identifier 'j' defined within the statement block of case label 1 is visible (i.e. can be used) only inside it. The identifier j is not visible (i.e. does not exist) outside the statement block in which it is defined. Hence, reference to j in the printf statement of case label 2 is not valid and leads to the compilation error.

# 18. Why does the following piece of code show just a sequence of zeros in its output?

```
main()
{
int number=2;
while(1)
{
printf("%d ",number);
number *= 2;
}
}
```

The code actually outputs

```
2 4 8 16 32 64 128 256 512 1024 2048 4096 8192 16384 -32768 0 0 0 0 0 0 0 0 0
0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 infinite times.
```

Initially number is two. It is represented in memory as:

| Sign Bit 16 MSB | Bit 15 | Bit 14 | Bit 13 | Bit 12 | Bit 11 | Bit 10 | Bit 9 | Bit 8 | Bit 7 | Bit 6 | Bit 5 | Bit 4 | Bit 3 | Bit 2 | Bit 1 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 |

Multiplying by two makes it four (i.e. equivalent to shifting in left direction by 1 bit).

| Sign Bit 16 MSB | Bit 15 | Bit 14 | Bit 13 | Bit 12 | Bit 11 | Bit 10 | Bit 9 | Bit 8 | Bit 7 | Bit 6 | Bit 5 | Bit 4 | Bit 3 | Bit 2 | Bit 1 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |

This shifting is continued and after 14 iterations, the number becomes:

| Sign Bit 16 MSB | Bit 15 | Bit 14 | Bit 13 | Bit 12 | Bit 11 | Bit 10 | Bit 9 | Bit 8 | Bit 7 | Bit 6 | Bit 5 | Bit 4 | Bit 3 | Bit 2 | Bit 1 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |