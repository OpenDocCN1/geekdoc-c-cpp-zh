C to pole B and requires f(n - 1) steps. The following formula expresses the steps:

```
f(n) = \begin{cases} 1 & \text{if } n \text{ is } 1 \\ f(n-1) + 1 + f(n-1) = 2f(n-1) + 1 & \text{if } n \ge 2 \end{cases}
(13.3)
```

It possible to find a closed form formula: f(n) is expressed without f(n - 1) appearing on the right side of the = sign.

```
f(n) = 2f(n - 1) + 1
= 4f(n - 2) + 2 + 1
= 2^k f(n - k) + 2^{k-1} + ... + 4 + 2 + 1
= 2^{n-1} f(1) + 2^{n-2} + ... + 4 + 2 + 1, when k = n - 1
= 2^{n-1} - 2^{n-2} + 2^{n-3} + ... + 4 + 2 + 1, because f(1) = 1
= 2^n - 1
(13.4)
```

# 13.4 Calculate Integer Partitions

TABLE 13.1: Partition integers 1 - 4.

1 = 1
2 = 1 + 1
   = 2
3 = 1 + 1 + 1
   = 1 + 2
   = 2 + 1
   = 3
4 = 1 + 1 + 1 + 1
   = 1 + 1 + 2
   = 1 + 2 + 1
   = 1 + 3
   = 2 + 1 + 1
   = 2 + 2 + 1
   = 2 + 2
   = 3 + 1
   = 4

A positive integer can be expressed as the sum of a sequence of positive integers. An integer partition creates such a sequence of integers. For example, 5 can be broken into the sum of 1 + 2 + 2 or 2 + 3. These two partitions use different numbers and thus are considered distinct partitions. The order of the numbers in the partition is also important. Thus, 1 + 2 + 2 and 2 + 1 + 2 are considered different partitions because 1 appears in different positions. Table 13.1 shows integer partition of one to four.

This question is the number of different partitions for a positive integer n. Let f(n) be the number of different partitions for integer n. When n is 1, there is only one way to partition it: the number 1. Thus, f(1) = 1. When n is larger than 2, the solution selects the first number. It must be an integer between 1 and n inclusively. After selecting the first number, we have to partition the remaining number. Thus for each of the n options for the first number, we need to consider the number of options for the remaining partition. The relationship can be expressed in Table 13.2.

TABLE 13.2: To partition n, the first number can be 1, 2, ..., n. The remaining number is n - 1, n - 2, ..., 0.

| First Number | Remaining Value |
|---|---|
| 1 | n - 1 |
| 2 | n - 2 |
| ... | ... |
| n - 1 | 1 |
| n | 0 |