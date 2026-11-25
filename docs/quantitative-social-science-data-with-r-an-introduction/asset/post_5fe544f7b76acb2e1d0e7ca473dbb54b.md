
note that the data includes cities of all different population sizes. First, let's read in the .csv file (englandrace.csv) and call it erace.

```
erace <- read.csv("englandrace.csv")
```

```
names(erace)
```

```
[1] "D" "Place" "pctwhite" "pctmixed" "pctasian"
[6] "pctblack" "pctchinese"
```

As we did in the previous examples, let's look at the mean and median for the percentage white in a city (pctwhite).

```
mean(erace$pctwhite)
```

```
[1] 86.57976
```

```
median(erace$pctwhite)
```

```
[1] 90.4
```

We see that the populations of English and Welsh cities have a mean of 86.6% and a median of 90.4% white. Relative to some American cities, English and Welsh cities have a much higher white population. When the median is larger than the mean, like in this case, it implies that there are outliers with lower values pulling the mean to be smaller.

Let's now look at the standard deviation.

```
sd(erace$pctwhite)
```

```
[1] 10.51689
```

We see that the standard deviation is 10.5%, much smaller than in the two previous examples. This implies there is a smaller spread of observations than we saw with St. Louis and Detroit. Now let's look at a histogram to get a fuller picture.

```
hist(erace$pctwhite, freq=FALSE, breaks=100)
```

Indeed, the histogram illustrates our conclusions from looking at the mean, median, and standard deviation. The mass of English and Welsh cities have white populations above 80%, but there are a few cities with a much smaller white population, including a few where the white population is a minority. Let's use freq to examine the exact lower values.

```
freq(erace$pctwhite, plot=FALSE)
```

Let's look at the two outliers in the distribution. We will use the which() function to locate the observation numbers. Within the parentheses, we specify the dataset erace and the values we

### Histogram of erace$pctwhite

![](img/9aa47ac6c15ba4a08fcad06256e9f2c6_122_0.png)

are looking to find (38.08 and 38.27), and we specify arr.ind=TRUE which tells R to give us array indexes of the variables.

```
which(erace == 38.08, arr.ind=TRUE)
```

```
row col
[1,] 36 3
```

```
which(erace == 38.27, arr.ind=TRUE)
```

```
row col
[1,] 229 3
```

We see that 38.08 refers to observation number 36 and 38.27 refers to observation 229. We can get the city name by the following commands, where the first number in the brackets is the observation number, and then we paste together the column numbers of the first three variables in the dataset.

```
erace[36, c(1:3)]
```

```
D Place pctwhite
36 267 Brent 38.08
```

```
erace[229, c(1:3)]
```

```
D Place pctwhite
229 258 Newham 38.27
```

We see that Brent has a white population of 38.08% and Newham has a white population of 38.27%. Brent is a borough in north west London, while Newham is a borough in east London.

## CONCLUSION

Understanding univariate and descriptive statistics, and how to implement them in R, provides a strong foundation for learning more advanced quantitative methods. Although these statistics are often not the most exciting thing in the world, they can provide valuable insight into data and variables as demonstrated in the previous section. In the next chapter, we explore ways of visualising data and variables in R.

## R PACKAGES USED IN THIS CHAPTER

- descr
- foreign
- haven

## R FUNCTIONS USED IN THIS CHAPTER

- freq() – frequency table from descr packages
- hist() – basic histogram
- length() – provides number of observations
- mean() – mean
- median() – median
- names() – provides names of saved values of object
- ordered() – order values in frequency table from descr package
- pnorm() – cumulative density function for normal distribution
- sd() – standard deviation
- sqrt() – square root
- table() – basic table
- var() – variance
- which() – identify specific observations

## ADDITIONAL RESOURCES

- Pollock, Philip H., III (2015) Essentials of Political Analysis, 5th edition. Washington, DC: CQ Press.
- Weisberg, Herbert (1992) Central Tendency and Variability, London: Sage. (Little Green Book on Sage Research Methods website.)

## Chapter Contents

- Reading in Data
- ggplot2 Basics
- Bar Plots
- Histograms
- Box Plots
- Scatterplots
- Multiple Plots
- Colour Considerations
- Conclusion
- R Packages Used in this Chapter
- R Functions Used in this Chapter
- Additional Resources

## VISUALISING DATA

The presentation of data and analysis in graphical form has become critical for researchers and students working with social science data. The unifying idea is how we create a graphical display that conveys a great deal of information – information that is often complicated – in its simplest form. Often this means displaying data in ways that average citizens can easily understand without having any data analysis background.

Up until the past couple of decades, graphical displays of data were sort of ugly. Most researchers were reduced to using built-in graphical functions in statistical programs or using Microsoft Excel to display data and results. Increases in computing power and a greater appreciation of data aesthetics (see Tufte, 2001) have led to advancements in data visualisations.

This chapter presents a sequence of different ways to visualise data using R’s built-in plotting functions and the revolutionary ggplot2 R package. There are now many other computer programs designed for data display, such as Tableau, but being able to do all the analysis and visualisations with R and RStudio offers a more manageable and efficient means for data visualisations. We will look at bar charts, then different ways to display histograms and box plots, and finally displaying scatterplots. We will quickly find that the ggplot2 package significantly improves on R’s built-in graphical displays. There is usually more code involved when using ggplot2, but the visual benefit is well worth the effort.

I strongly recommend checking out Hadley Wickham’s (2009) book ggplot2: Elegant Graphics for Data Analysis as well as the ggplot2 website (http://ggplot2.tidyverse.org/index.html) for more details and options. Additionally, Wickham and Garrett Grolemund’s (2017) book R for Data Science provides an excellent update of ggplot2’s functionality (http://r4ds.had.co.nz/).

By the end of this chapter, you should be able to:

- Understand when you can use different types of plots
- Understand the foundations and basics of ggplot2
- Understand how to create and interpret:
  - bar plots
  - histograms
  - box plots
  - scatterplots
- Understand how to include multiple plots in one plot

## READING IN DATA

First, we will set our working directory and read in the 2014 Scottish Social Attitudes Survey data.

```
setwd("C:/QSSD/Chapter 8 - Graphics")
getwd()
[1] "C:/QSSD/Chapter 8 - Graphics"
library(foreign)
data <- read.dta("2014 Scottish Social Attitudes.dta")
```

We can use the command names(data) to display the variable names in our Console window.

## ggplot2 BASICS

Before we get into the nitty-gritty of producing various types of visualisation, it is necessary to discuss the basics of the ggplot2 library. We will use ggplot2 to refer to the R package and ggplot() to refer to the plotting function. Once we know the basics of ggplot2, we can more easily alter our code to produce different types of plots.

Although the ggplot2 library includes the function qplot, which stands for quick plot and is great for getting aesthetically pleasing plots quickly, many quantitative social scientists and researchers recommend using the proper ggplot2 functions. The reason is that ggplot2 is extremely flexible, allowing you to do anything from the simplest to the most advanced plot using the same basic structure of commands. There is not enough space in this chapter or book to go through all the options for ggplot2, but we will examine a few different common options throughout this chapter.

The general concept of ggplot2 is to think of plots as a combination of layers. We start with a layer for our x- and y-axes, then we add a layer for the type of plot we want, and then we add a layer for the plot labels, etc. To get a basic (x, y)-axis plot layer we use the ggplot() function where in parentheses we include the specific data to be used (here we have named our data data).

```
library(ggplot2)
ggplot(data=data)
```

Next, we add another layer to the base plot so that each part of the plot is in fact a distinct layer. To add the next layer, we simply include the + symbol after the parentheses. We specify the type of plot we want by using the geom functions, where ‘geom’ simply stands for ‘geometric object’. For example, we can use the functions geom_bar() for a bar plot, or geom_histogram() for a histogram. There are actually numerous geoms available and we will use the most relevant ones for our needs; to see all of the options just google it. Next, we use the mapping argument to specify the x- and y-axis variables; the mapping argument is a new feature of the package since Wickham’s original ggplot2 book (2009). The specific x and y variables are always inside the aes() argument, where aes stands for aesthetics and is the key code for telling R what is being done in the plot.

In addition to these core plot layers, there are numerous options we can add and use to change the appearance of our plots in ggplot2, such as colours, shading, and labels. As noted previously, there is not enough space to discuss all these options in this book, but they are easy to locate on the internet.

## BAR PLOTS

### Basic Bar Plots

Bar plots are one of the common ways that data is displayed. You have probably come across bar charts in the news and may have already had to create them in primary, secondary school, and/or university. We use bar plots to visually represent nominal- and ordinal-level variables. Bar plots have spaces between the bars which indicate that the variable is not continuous and may or may
