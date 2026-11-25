| 70 | 349 | 8.17139 | 8.25059 | 81.42 |
| 71 | 20 | 0.46827 | 0.47281 | 81.89 |
| 72 | 8 | 0.18731 | 0.18913 | 82.08 |
| 73 | 4 | 0.09365 | 0.09456 | 82.17 |
| 74 | 3 | 0.07024 | 0.07092 | 82.25 |
| 75 | 22 | 0.51510 | 0.52009 | 82.77 |
| 76 | 2 | 0.04683 | 0.04728 | 82.81 |
| 77 | 4 | 0.09365 | 0.09456 | 82.91 |
| 78 | 1 | 0.02341 | 0.02364 | 82.93 |
| 80 | 18 | 0.42145 | 0.42553 | 83.36 |
| 81 | 3 | 0.07024 | 0.07092 | 83.43 |
| 82 | 3 | 0.07024 | 0.07092 | 83.50 |
| 83 | 3 | 0.07024 | 0.07092 | 83.57 |
| 84 | 10 | 0.23414 | 0.23641 | 83.81 |
| 85 | 340 | 7.96066 | 8.03783 | 91.84 |
| 86 | 26 | 0.60876 | 0.61466 | 92.46 |
| 87 | 4 | 0.09365 | 0.09456 | 92.55 |
| 88 | 1 | 0.02341 | 0.02364 | 92.58 |
| 89 | 3 | 0.07024 | 0.07092 | 92.65 |
| 90 | 25 | 0.58534 | 0.59102 | 93.24 |
| 91 | 2 | 0.04683 | 0.04728 | 93.29 |
| 92 | 2 | 0.04683 | 0.04728 | 93.33 |
| 93 | 4 | 0.09365 | 0.09456 | 93.43 |
| 94 | 4 | 0.09365 | 0.09456 | 93.52 |
| 95 | 12 | 0.28096 | 0.28369 | 93.81 |
| 96 | 3 | 0.07024 | 0.07092 | 93.88 |
| 97 | 4 | 0.09365 | 0.09456 | 93.97 |
| 98 | 6 | 0.14048 | 0.14184 | 94.11 |
| 99 | 11 | 0.25755 | 0.26005 | 94.37 |
| 100 | 238 | 5.57247 | 5.62648 | 100.00 |
| Na's | 41 | 0.95996 | | |
| Total | 4271 | 100.00000 | 100.00000 | |

The variable trump is an interval-level variable, because the '0' value does not mean feelings towards Trump do not exist, it means respondents really do not like him. Since trump is interval, we can look at all the descriptive statistics we discussed in Chapter 7. First, what is the mode here? Again, the mode is the value in a variable that occurs most frequently. Either we can look at the table or at the histogram to figure this out. As should be fairly obvious, the mode is value 0 – the really don't like Trump category. Next, let's run code for the median, mean, and standard deviation.

```
median (nes$trump, na.rm=TRUE)

[1] 30

mean (nes$trump, na.rm=TRUE)

[1] 36.95225
```