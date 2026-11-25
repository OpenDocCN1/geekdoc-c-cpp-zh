
Based on the scatterplot, what is a good, intuitive hypothesis? As with alcohol consumption, there is not a clear-cut pattern here. It appears that there are fewer high BMI values as consumption increases, but there are also few low BMI values with higher levels of fruits and veggies. Therefore, we are justified in writing a hypothesis with the expectation in either direction. Let's write it based on the intuition that people who eat more fruits and veggies probably are healthier and thus probably have lower BMI values:

> Respondents who eat a large number of fruits and vegetables per day are expected to have lower BMI values than respondents who eat a small number of fruits and vegetables per day.

We could also phrase this as:

> As respondents' intake of fruits and vegetables per day increases, their BMI values are expected to decrease.

We would also be correct if we wanted to flip things around:

> Respondents who eat a small number of fruits and vegetables per day are expected to have higher BMI values than respondents who eat a large number of fruits and vegetables per day.

Notice that this hypothesis provides the same expectation as the first hypothesis; it is just that we flipped the high and low values for fruits and vegetables consumption in the sentence.

There are times when looking at data visualisations provides us with very clear expectations between predictor and outcome variables. Other times, data visualisations do not necessarily make things so clear, and in these cases using intuition is the best way to go. In later chapters in this book we move beyond visualisations and learn more rigorous statistical techniques for determining relationships. However, the point of this section was to get practice at looking at data and developing good hypotheses that describe the expected relationship between predictor and outcome variables.

## CONCLUSION

This chapter presented and discussed what makes 'good' empirical hypotheses – hypotheses that are clear and empirically and quantitatively testable. Much of the material may seem pedantic and dull, but understanding how to assemble and develop good hypotheses is critical for aiding your data analysis and being able to interpret and discuss the results you find. Hopefully, this chapter will have set you on the right path and the number of examples has offered you solace and confidence in your hypothesis writing ability.

## ADDITIONAL RESOURCES

- Johnson, Janet Buttolph, Reynolds, H.T. and Mycoff, Jason D. (2015) Political Science Research Methods, 8th edition. Washington, DC: CQ Press.

## Chapter Contents

- Frequency Distributions and Tables
- Measures of Central Tendency
- Measures of Dispersion
- Z-scores
- Examples
- Conclusion
- R Packages Used in this Chapter
- R Functions Used in this Chapter
- Additional Resources

## UNIVARIATE AND DESCRIPTIVE STATISTICS

When encountering a dataset for the first time, we ordinarily like to perform some univariate and descriptive statistics on our variables of interest. As is obvious from the name, univariate statistics simply means statistics for one variable and descriptive statistics means information that describes the attributes of a variable. We look at univariate and descriptive statistics to get a sense of the data and variables, problems that we may face, and methods we may choose. Ordinarily we do not conclude our analysis with univariate and descriptive statistics, and often we may not even include the information in a paper or report; we instead perform bivariate and multivariate analysis. These statistics are, in essence, for our information and something that the reader might not really care about.

We will begin this chapter by considering frequency distributions and tables, and then move on to measures of central tendency, measures of dispersion, and z-scores. The chapter concludes with three examples of applying univariate and descriptive statistics to understand the racial composition of cities in the USA and UK.

Understanding levels of measurement of variables is critical at this stage. The level of measurement of a variable tells us what type of descriptive statistics we can consider and provide. Sometimes this will be quite obvious, other times it may be a bit tricky, and there are times when it is a grey area. Though univariate and descriptive statistics might not be the most exciting analysis, they are critical for more advanced analysis; not looking at them is akin to trying to drive a car without a steering wheel.

By the end of this chapter, you should be able to:

- Understand frequency distributions and tables
- Know how to create more appealing frequency tables
- Understand measures of central tendency and dispersion
- Understand the appropriate uses of univariate and descriptive statistics
- Implement univariate and descriptive statistics in R
- Understand the normal distribution
- Understand how to calculate and interpret z-scores in R

## FREQUENCY DISTRIBUTIONS AND TABLES

Often the first thing we do when we encounter a new variable is to look at the variable's frequency distribution. Some students recoil at the phrase distribution as it sounds statistically scary. Here, though, a frequency distribution simply tells us how many observations there are at different values of a variable. If we were sadists, or did not have a computer, we could look at a datasheet and count them up by hand. Instead we look at frequency distributions by using a frequency table – here for one variable. This table provides a summary of a variable's values into a condensed and easy-to-understand presentation. We can use frequency tables to look at any variable from any dataset.

Let's look at a couple of variables from the 2012 Voter Fraud News Coverage dataset (2012 Voter Fraud.csv), which includes the number of news articles on voter fraud during the 2012 US presidential election in major newspapers in each of the 50 US states. We first set the working directory, read in the data, and rename the data vfraud.

```r
setwd("C:/QSSD/Chapter 7 -- Univariate & Descriptive Statistics")
getwd()
```

[1] "C:/QSSD/Chapter 7 -- Univariate & Descriptive Statistics"

```r
vfraud <- read.csv("2012 Voter Fraud.csv")
names(vfraud)
```

[1] "state"         "newspaper"     "total"
[4] "preelection"   "postelection"  "circulation"
[7] "battleground"  "restrlaws2012" "pct_black"
[10] "pct_white"     "pct_hispanic"  "pct_prrevote_2008"
[13] "pct_massconservy" "vep08_turnout" "pct_alec"
[16] "conpct_m"      "cases"         "allcases"
[19] "gap_unified_state"

Let's look at a frequency table for the variable `battleground`, which is a dummy variable for whether a state was a battleground or not during the 2012 US presidential election, where 1 = 'battleground state'. As we will see in Chapter 10, there are a number of ways of displaying tabular information, but here we will keep it simple and just use the built-in R function `table()`.

```r
table(vfraud$battleground)
```

| 0 | 1 |
|---|---|
| 42 | 8 |

We get output with two rows of information. The top row tells us the different values for the variable `battleground`, while the second row tells us the number of observations at each value. We see there are 8 states that were battlegrounds and 42 states that were not battlegrounds in the 2012 election.

Now, let's look at a frequency table for the variable `total`, which is the number of articles by newspaper.

```r
table(vfraud$total)
```

| 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 11 | 12 | 13 | 14 | 15 | 16 | 18 | 20 | 21 | 22 | 24 | 25 | 27 | 28 | 29 | 40 | 48 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 1 | 2 | 4 | 5 | 2 | 1 | 4 | 2 | 2 | 2 | 1 | 1 | 2 | 2 | 2 | 1 | 3 | 1 | 2 | 2 | 2 | 1 | 1 | 1 | 1 | 1 |

Here, we see that there is 1 newspaper that had 0 articles, 1 newspaper that had 1 article, 2 newspapers that had 2 articles, etc.

It should be obvious that this frequency table is rather ugly to look at – there are many values and it does not do a good job of summarising the variable. If we wanted to show and include this table in a paper or report, we would probably want to collapse the categories and present a recoded version. Using what we learned in Chapter 5, we can recode `total` to make it appear
