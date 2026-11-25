# 10.1.9 Generate multiple tables from a for-loop (*)

One common confusion about kable() is that it does not work inside forloops. This problem is not specific to kable() but exists in many other packages, too. The reason is a little complicated. In case you are interested in the technicality, it is explained in the blog post “The Ghost Printer behind Toplevel R Expressions.”¹

TABLE 10.3: Two tables created by knitr::kable().

| SPEED | DISTANCE | | mpg | cyl | disp |
|---|---|---|---|---|---|
| 4 | 2 | Mazda RX4 | 21 | 6 | 160 |
| 4 | 10 | Mazda RX4 Wag | 21 | 6 | 160 |
| 7 | 4 | Datsun 710 | 23 | 4 | 108 |
| | | Hornet 4 Drive | 21 | 6 | 258 |
| | | Hornet Sportabout | 19 | 8 | 360 |

You may expect the following code chunk to generate three tables, but it will not:

```
```{r}
for (i in 1:3) {
  knitr::kable(head(iris))
}
```
```

You have to explicitly print the kable() results, and apply the chunk option results = 'asis', e.g.,

```
```{r, results='asis'}
for (i in 1:3) {
  print(knitr::kable(head(iris)))
}
```
```

¹https://yihui.org/en/2017/06/top-level-r-expressions/