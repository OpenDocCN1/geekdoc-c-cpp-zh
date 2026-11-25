```
drugs2 <- na.omit(drugs)
```

We now see that our subsetted dataset drugs2 has 0 observations and 55 variables. This means that all of the observations had a least one missing value and thus all were cut from the subsetted data. It demonstrates that using the brute-force na.omit() function might not be the best idea for all datasets. In this case, for drugs, we would want to only remove the missing values using the options in R statistical analysis functions.

# Subsetting to Create Smaller Datasets

Let's now examine how to subset a large dataset by keeping only a few variables, thus creating a smaller dataset. We commonly create smaller datasets when we get secondary data with hundreds or thousands of variables, and we are only interested in a handful. Creating a smaller version of the dataset makes performing analysis much more manageable.

Here we will make use of the logically named subset() function. Within the parentheses we need to include the name of the dataset and the variables we want to keep using the select() option. Let's use the csvdata dataset and keep only the variables council_area and urban. We will keep the variables by using the concatenate function (c()), which allows us to combine multiple vectors (here the vectors are variables). Let's name this new dataset csvdatasmall.

```
csvdatasmall <- subset(csvdata, select=c(council_area, urban))
head(csvdatasmall)
```

```
council_area urban
1 Aberdeen City 0
2 Aberdeen City 0
3 Aberdeen City 0
4 Aberdeen City 0
5 Aberdeen City 0
6 Aberdeen City 0
```

We see in the Environment window, and as is confirmed by using the head() function, that our new dataset csvdatasmall does in fact only contain the two variables, council_area and urban. In particular, the output shows that Aberdeen City, at the least the first six council areas, is classified as 0 (which equals 'rural' for the variable urban).

If we wanted to keep a specific range of variables from the original dataset, we could make use of ':', which in R means 'through to', inside the select() option. To tell R to keep the variables from council_area through to illness, we write

```
csvdatasmall2 <- subset(csvdata, select=c(council_area:illness))
head(csvdatasmall2)
```

```
council_area health_board pct_school_attend alcohol population
1 Aberdeen City Grampian 86 103 904
2 Aberdeen City Grampian 83 33 830
```