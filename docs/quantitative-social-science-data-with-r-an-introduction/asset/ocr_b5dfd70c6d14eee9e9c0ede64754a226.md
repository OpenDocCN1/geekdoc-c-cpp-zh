# Histogram of wayne$pcwhiteonerace2010

![](bbox=[0.25, 0.15, 0.85, 0.4])

# Example II: Racial Segregation in St. Louis, Missouri USA

Let's look at a similar demonstration of the usefulness of combining measures of central tendency and dispersion. This time let's look at the race of the voting-age population for voting precincts in St. Louis for the 2012 US presidential election, a similar measure to the previous example. The data is named `stlprec12.dta` and it is in Stata 14 format. Again, the R package `foreign` can only read in data in Stata 12 (or earlier) format. We will use the `read_dta()` function from the haven package to read in the data which we will call `stl`.

```
```r
library(haven)
stl <- ("stl12.dta")
names(stl)
[1] "FID_1" "WARD10" "PREC10" "bvpc"
```
```

Let's look at the variable `bvpc`, which is the black percentage of voting-age population by voting precinct in St. Louis. As we did previously, let's first look at the mean and median.

```
```r
mean(stl$bvpc, na.rm=TRUE)
[1] 47.32599
median(stl$bvpc, na.rm=TRUE)
[1] 42.5135
```
```