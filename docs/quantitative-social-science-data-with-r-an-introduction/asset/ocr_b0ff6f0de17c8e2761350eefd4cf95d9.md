dispersion. We can actually get both from the table. The mode is 1 = 'Strong Democrat' with 20.8% of the observations, and the median is value 4 = 'Independent'; again, we can figure out the median by looking at the cumulative percentage column and locating the category that includes 50%. We can also find the median by using the median() function.

```
median(nes$pid, na.rm=TRUE)
```

```
Error in median.default(nes$pid, na.rm = TRUE) : need numeric data
```

We see that we cannot use pid in the median() function, because pid is considered a factor variable and thus not ordered. Instead, we need to use the numeric version of partisan identification pid.num.

```
median(nes$pid.num, na.rm=TRUE)
```

```
[1] 4
```

We find that the median is indeed value 4.

Political ideology. Since our variable for political ideology is similar in structure to our variable for partisan identification, we already know that it is ordinal. Let's look first at the frequency distribution.

```
freq(ordered(nes$ideology))
```

![](bbox=[0.15, 0.55, 0.75, 0.8])

| ordered(nes$ideology) | Frequency | Percent | Valid Percent | Cum Percent |
|---|---|---|---|---|
| 1. Extremely Liberal | 146 | 3.418 | 4.419 | 4.419 |
| 2. Liberal | 506 | 11.847 | 15.315 | 19.734 |
| 3. Slightly Liberal | 380 | 8.897 | 11.501 | 31.235 |
| 4. Moderate | 895 | 20.955 | 27.088 | 58.323 |