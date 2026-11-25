# Missing Values

When reading in data and before we perform statistical analysis, we often need to deal with the missing values in some way. Ordinarily, we either tell R to simply ignore those values when performing analysis (known as pairwise deletion) or delete from the sample any observations with missing values for the variables we are using (known as listwise deletion). In the next chapter, we will look more at recoding variables, where we often make certain variable values missing, but here we will look at dealing with missing values in the aggregate.

We already talked about reading in data with missing values, but often we want to work with data that has no missing values. Many statistical applications in R allow us to remove missing values from the particular analysis, as in 'on the fly', instead of having a dataset that has no missing values. The tricky thing is that the code for removing or ignoring missing values is different depending on the statistical function in R. Possible options we commonly come across include:

+   * na.rm=TRUE or na.rm=FALSE, where na.rm stands for 'missing value remove'.
+   * na.action=na.omit or na.action=na.exclude, where na.action stands for the 'action' to be taken with missing values. Both na.omit and na.exclude perform the same job of simply removing the missing values from the analysis.

Below is an example of how we would use na.rm=TRUE for the mean() function.

```
mean(csvdata$population, na.rm=TRUE)
```

```
[1] 766.5711
```

We will make further use of these missing value options later on in the book when engaging with statistical analysis.

# Changing Variable Types

As mentioned above, there are situations when R reads in variables with the wrong variable type or we want to change the variable type. There are a number of different conversions we can make to variables, but we will just consider three: as.numeric(), as.character(), and as.factor(). All of these as.() functions coerce a variable to be a certain type. It is good practice when converting the variable type to create a new variable, through creating a new object. Let's look at the variable council_area from the dataset csvdata. Remember, council_area is currently considered a factor variable. First, let's convert it to a numeric variable using as.numeric and name the new variable council_area_num.

```
csvdata$council_area_num <- as.numeric(csvdata$council_area)
```

```
class(csvdata$council_area_num)
```

```
[1] "numeric"
```

Using class, we see that our new variable council_area_num is now a numeric variable.

Let's now convert council_area to a character variable using as.character(). We will name this new variable council_area_char.