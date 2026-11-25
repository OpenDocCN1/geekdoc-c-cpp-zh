Now let's look at a relationship where Kendall's tau-B is the appropriate measure of association – when there are the same number of rows and columns in a crosstab. We will use LetIn_NoNa as our predictor variable, which asks respondents' opinions on the level of immigration to the UK. We will flip the coding and add labels using the recode() function, and call our variable letin. As with trust2, if we use the full value labels the table will not fit into our Console window. So, we will use abbreviations to make the table smaller. 1 = 'R Lot' for 'Reduced a Lot', 2 = 'R Little' for 'Reduced a Little', 3 = 'RS' for 'Remain the Same', 4 = 'I Little' for 'Increased a Little', and 5 = 'I Lot' for 'Increased a Lot'.

```
data$letin <- recode(data$letin_NoNa, "1=5. 'MM Fair'; 2='4. I Little'; 3='3. RS'; 4='2. I Lot'; 5='1. R Lot'")
```

| | 1. R Lot | 2. R Little | 3. RS | 4. I Little | 5. I Lot |
|---|---|---|---|---|---|
| | 611 | 400 | 361 | 66 | 32 |

We will use UKSpendGB_NoNa as our outcome variable, which asks respondents about the fairness of UK government spending in Scotland compared to other areas of the UK. We will also recode this variable in a similar manner to our predictor variable and call it spend. We will abbreviate the labels as 1 = 'ML Fair' for 'Much Less Than Fair', 2 = 'LL Fair' for 'Little Less Than Fair', 3 = 'PM Fair' for 'Pretty Much Fair', 4 = 'IM Fair' for 'Much More than Fair', 5 = 'MM Fair' for 'Much more than Fair'.

```
data$spend <- recode(data$UKSpendGB_NoNa, "1=5. 'MM Fair'; 2='4. I Little'; 3='3. PM Fair'; 4='2. LL Fair'; 5='1. ML Fair'")
```

| | 1. ML Fair | 2. LL Fair | 3. PM Fair | 4. IM Fair | 5. MM Fair |
|---|---|---|---|---|---|
| | 197 | 448 | 552 | 147 | 44 |

Now let's do a crosstab between our two variables. What would be a reasonable hypothesis here?

```
CrossTable(data$spend, data$letin, prop.c=TRUE, prop.t=FALSE, prop.r=FALSE, prop.chisq = FALSE, total.c=FALSE, total.r=FALSE)
```

```
Cell Contents
|-------------------------------|
| N |
|-------------------------------|
| N / Col Total |
|-------------------------------|
```

| data$spend \ data$letin | 1. R Lot | 2. R Little | 3. RS | 4. I Little | 5. I Lot |
|---|---|---|---|---|---|
| 1. ML Fair | 124 | 30 | 27 | 7 | 5 |
| | 0.221 | 0.080 | 0.081 | 0.117 | 0.161 |