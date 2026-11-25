deal' to 'favor a great deal'. Again, the numeric conversion renumbers the values, but since we are labelling the values, we will also put our final variable back on a 1 to 7 scale. We will name the factor version wall and the numeric version wall.num.

```
class(nes$V161196x)
[1] "factor"
table(nes$V161196x)
```

| Label | Count |
| :--- | ---: |
| -9. RF (-9) in V161196 or V161196a | 12 |
| -8. DK (-8) in V161196 or V161196a (FTF only) | 11 |
| 1. Favor a great deal | 880 |
| 2. Favor a moderate amount | 407 |
| 3. Favor a little | 82 |
| 4. Neither favor nor oppose | 934 |
| 5. Oppose a little | 87 |
| 6. Oppose a moderate amount | 347 |
| 7. Oppose a great deal | 1511 |

```
nes$wall <- as.numeric(nes$V161196x)
table(nes$wall)
```

| 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|
| 12 | 11 | 880 | 407 | 82 | 934 | 87 | 347 | 1511 |

```
nes$wall <- recode(nes$wall,"1=2;NA=3;7. Favor a Great Deal';4='6. Favor
Moderately';5='5. Favor a Little';6='4. Neither Favor nor
Oppose';7='3. Oppose a Little';8='2. Oppose Moderately';
9='1. Oppose a Great Deal'", as.factor=TRUE)
```

```
class(nes$wall)
[1] "factor"
table(nes$wall)
```

| Label | Count |
| :--- | ---: |
| 1. Oppose a Great Deal | 1511 |
| 2. Oppose Moderately | 347 |
| 3. Oppose a Little | 87 |
| 4. Neither Favor nor Oppose | 934 |