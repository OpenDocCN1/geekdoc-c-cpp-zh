not be ordered. Let's create some bar plots using the data from the 2014 Scottish Social Attitudes Survey that we read in previously.

The first variable we will do a bar plot for asks respondents which political party they support and/or identify with. This variable is at the nominal level and we can double-check that it is classified as a factor variable by using the class() function.

```
class(data$Party_Labels)
[1] "factor"
```

Let's first create a bar plot using R's built-in barplot() function. It is worth our time to look at this function since it is commonly used, particularly when we want to get a quick look at some variable or data.

We need to first create an object (party) using the table() function that counts up the values of each category of Party_Labels and then we use the barplot() function.

```
party <- table(data$Party_Labels)
barplot(party)
```

![](bbox=[0.25, 0.45, 0.85, 0.7])

This creates a simple bar plot. One obvious issue is that, without looking up the codebook, we do not know what all the values mean because only some labels are printed due to size. To remedy this problem, let's create a new version of Party_Labels where we have shorter labels. We will use the plyr package and map the original values to shorter labels using the mapvalues() function. We need to make sure the old values match the new labels. For example, we include the option from=c("1. Conservative", ...) and then to=c("1. Cons", ...); this tells R to take value "1" and relabel it "1. Cons".