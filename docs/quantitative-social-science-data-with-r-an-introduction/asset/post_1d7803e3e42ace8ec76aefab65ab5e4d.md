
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

![](img/9aa47ac6c15ba4a08fcad06256e9f2c6_129_0.png)

This creates a simple bar plot. One obvious issue is that, without looking up the codebook, we do not know what all the values mean because only some labels are printed due to size. To remedy this problem, let's create a new version of Party_Labels where we have shorter labels. We will use the plyr package and map the original values to shorter labels using the mapvalues() function. We need to make sure the old values match the new labels. For example, we include the option from=c("1. Conservative", ...) and then to=c("1. Cons", ...); this tells R to take value "1" and relabel it "1. Cons".

```
library(plyr)
```

```
data$partyid <- mapvalues(data$Party_Labels, from = c("1.",
"Conservative", "2. Labour", "3. Liberal Democrat",
"4. SNP", "5. Green Party", "6. UKIP"), to = c(
"1. Cons", "2. Lab", "3. Lib Dems", "4. SNP",
"5. Greens", "6. UKIP"))
```

```
table(data$partyid)
```

| | 1. Cons | 2. Lab | 3. Lib Dems | 4. SNP | 5. Greens | 6. UKIP |
|---|---|---|---|---|---|---|
| | 191 | 443 | 70 | 363 | 42 | 37 |

Now, our variable partyid has shortened labels and we can go ahead and create a bar plot.

```
party2 <- table(data$partyid)
barplot(party2)
```

![](img/9aa47ac6c15ba4a08fcad06256e9f2c6_130_0.png)

Even with the labels, the bar plot is not too appealing. Let's improve on the look by using ggplot().

## Bar Plots with ggplot

When we are only looking at a single variable to plot using ggplot(), we do not specify the x and y variables, because by default there is only one variable. Let's create an initial bar plot using just the variable partyid. Before we do, we need to deal with a tricky issue: if missing values (NAs) exist in the variable(s) we are looking to plot, they will show up in the plot. In order to get rid of NAs in the bar plot, we subset the data and tell R to plot only non-missing values of the variable partyid. To do so, we specify !is.na, which means 'not NA', in the subset() argument. We will call the subsetted data data1.

If you run the code in the standard RStudio environment, where the plots are in the bottom right-hand window, you are likely to see that labels for partyid overlap one another. You could drag the window to make it larger. Another option that I prefer is to have the plot pop out in its own window. To do so, we use the x11() function before the ggplot commands.

```
data1 <- subset(data, !is.na(partyid))
x11()
ggplot(data = data1) +
geom_bar(mapping = aes(partyid))
```

![](img/9aa47ac6c15ba4a08fcad06256e9f2c6_131_0.png)

In the RStudio environment, using x11() makes it much easier to see the labels and what the bar plot is conveying. So, what do we find? The largest number of respondents identify with the Labour Party, followed by the Scottish Nationalist Party (SNP), and then the Conservative Party.

If we want to change the colour of the bars, we simply include the option fill= in the geom_bar() argument and then whatever colour we want to include.

```
x11()
ggplot(data = data1) +
geom_bar(mapping = aes(partyid), fill="blue")
```

![](img/9aa47ac6c15ba4a08fcad06256e9f2c6_132_0.png)

Using `ggplot()` also makes it easy to include a second variable in the bar plot. We will use a variable asking about how much the respondent believes the UK government can be trusted to have the people's best interest in mind (`GovTrust_NoNa`). In order to include the variable in the bar plot we need to make sure it is a factor variable and we will rename it trust.

```
data$trust <- as.factor(data$GovTrust_NoNa)
class(data$trust)
[1] "factor"
```

Next, we will recode the values of our new variable trust, using the `car` package, so that the values represent increasing levels of trust in the UK government, from 1 = ‘never trust’ to 4 = ‘always trust’.

```
library(car)
Loading required package: carData
data$trust <- recode(data$trust, "1='4. Always Trust';
2='3. Usually Trust'; 3='2. Sometimes Trust';
4='1. Never Trust'")
```

| 1. Never Trust | 2. Sometimes Trust | 3. Usually Trust |
|---|---|---|
| 592 | 676 | 169 |
| 4. Always Trust | | |
| 34 | | |

Again, we need to get rid of the NA values in the variables we are going to plot. So we subset the data requesting only non-missing values from `partyid` and `trust`, and call the subsetted data `data2`.

```
data2 <- subset(data, !is.na(partyid) & !is.na(trust))
```

Now we can do the bar plot for partyid and trust. This time, though, we specify that the second variable (trust) will provide the colours by including fill=trust within the aes() argument.

```
x11()
ggplot(data = data2) +
  geom_bar(mapping = aes(partyid, fill=trust))
```

![](img/9aa47ac6c15ba4a08fcad06256e9f2c6_133_0.png)

When including trust in the UK government, what does the bar plot tell you? Apart from a few respondents saying you can always trust the UK government, it appears that large numbers of Labour Party and SNP identifiers say you can never trust the government. But the number of Conservative Party and Liberal Democrat Party identifiers who say you can never trust the government is relatively small. This is perhaps unsurprising since when the survey was administered the Conservative and Liberal Democrat coalition formed the majority in Parliament; and thus if those party's identifiers said you can never trust the government, by implication it meant the party they identify with.

Sometimes bar plots like the one we just created can be a little confusing. Instead, we might want to de-stack the colours and put them side by side for each x-axis category. We can do this by adding the option position="dodge" to the geom_bar() argument; notice the code is outside the aes() argument.

```
x11()
ggplot(data = data2) +
  geom_bar(mapping = aes(partyid, fill=trust), position="dodge")
```

![](img/9aa47ac6c15ba4a08fcad06256e9f2c6_134_0.png)

This provides the same information as the previous bar plot, but perhaps in an easier-to-understand format.

We can also change the colours to shades of grey by adding the scale_fill_grey() function, because we often cannot afford to print colours in our documents. Note that we add this as a new layer and not within the geom_bar() or aes() arguments.

```
x11()
ggplot(data = data2) +
  geom_bar(mapping = aes(partyid, fill=trust)) +
  scale_fill_grey()
```

![](img/9aa47ac6c15ba4a08fcad06256e9f2c6_134_1.png)

If we want to include our plots in a paper or presentation, it is best practice to include informative labels so the plots are easier to understand. We can do this by adding the `labs()` function to our plot. Besides adding a label for the x-axis and the title of the plot, we can also change the legend name so that it is more informative than the variable name. To do so, we add the option `fill=` and the name of the `labs()` function. Note that this corresponds to the `fill=trust` code in the `geom_bar()` function.

```
x11()
ggplot(data = data2) +
geom_bar(mapping = aes(partyid, fill=trust)) +
labs(x="Parties", title="Respondent Party Identification by Government Trust",
fill="Govt Trust")
```

![](img/9aa47ac6c15ba4a08fcad06256e9f2c6_135_0.png)

Unless we are using R Markdown, we need to save our plots in order to include them in our papers and presentations using Word, PowerPoint, LaTeX, etc. To save the plot when using `x11()`, we just need to click on `File` in the menu bar and then click on `Save As` and choose the file format we want. There are few different format options, but generally we save plots as either PDFs or image files (e.g. .png, .jpeg) to a folder of our choosing. To save the plot from the `Plots` window in RStudio, we just click on `Export` and then choose the file type we want (i.e. PDF or image file). The plot will then be automatically saved to our working directory.

## HISTOGRAMS

Histograms are very similar to bar plots, but are used to represent interval- and ratio-level variables. While bar charts have spaces between the bars, histograms do not since interval- and ratio-level variables are generally continuous and there is order to their values. Understanding what histograms are showing us is similar to what we saw and discussed with bar plots.
