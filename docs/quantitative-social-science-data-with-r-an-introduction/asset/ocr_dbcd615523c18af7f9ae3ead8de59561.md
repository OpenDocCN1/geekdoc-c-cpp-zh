instead of just the first or second occurrence. So, we want to get rid of $ and commas, and replace them with an empty space so that the numbers can be read by R. We will do the replacement and convert the variable into numeric at the same time. We do this by “wrapping” the as.numeric() function around the gsub() function. For gsub(), we first say what we want to replace (“[$]”), second what we want replaced with (“”, which means empty space), and third for what variable (Revenues). So that we do not mess up the original variable, let’s create a new one named, ingeniously, Revenues2. We can then check whether we were successful by using the class() and head() functions.

```
boxoffice$Revenues2 <- as.numeric(gsub("[$]", "", boxoffice$Revenues))
class(boxoffice$Revenues2)
[1] "numeric"
head(boxoffice$Revenues2)
[1] 760507625 658672302 623357910 534858444 474544249 460998882
```

We see that our new variable Revenues2 is of numeric type and that the dollar signs and commas have been removed. If this all seems a bit advanced, do not worry, because it is. Figuring out how to do things like this is where the internet comes in very handy!

# SUBSETTING DATA

The next thing to consider is how to subset our data, which simply means creating a smaller version of our data. There are a variety of reasons why we may want to subset our data, but typically we do it as a means of getting rid of missing values or creating a smaller, more manageable version of a larger dataset. Let’s go through how we would tackle both of those tasks.

# Subsetting for Missing Values

Above, we looked at how to get rid of and/or ignore missing values in our data. An alternative approach is to just create a new dataset that does not include any missing values. This is a rather brute-force way to deal with missing values, but if our data has many observations and we only have a few missing values it is kosher. The most basic way of doing this is through use of the na.omit() function. We put our original dataset in the parentheses of na.omit(), and this will create a new object that is our subsetted data. To demonstrate how this procedure works, we will make use of a different dataset than simd. We will use data from the 2012 Smoking and Drug Use Amongst English Students survey (2012smokedrugs.dta): notice that the .dta means it is a Stata data file and so we need to run library(foreign). To minimise the amount of typing, and possible errors, we will call the data drugs.

```
library(foreign)
drugs <- read.dta("2012smokedrugs.dta")
```

We see in the Environment window that the dataset drugs has 7589 observations and 55 variables. Now, let’s subset the data to get rid of any observations that have a missing value using the na.omit() function, and let’s call this new dataset drugs2.

![](bbox=[0.87, 0.37, 0.95, 0.44])