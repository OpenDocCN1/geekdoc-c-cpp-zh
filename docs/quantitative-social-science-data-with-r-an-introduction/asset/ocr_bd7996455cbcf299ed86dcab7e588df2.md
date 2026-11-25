```
library(haven)
dtadata2 <- read_dta("simd.dta")
```

If we look at the Environment window, everything looks kosher with reading in this Stata version 13 dataset. Now let's quickly look at reading in SPSS data files using the haven package's function read_sav().

```
savdata <- read_sav("simd.sav")
```

Finally, let's read in an SAS data file by using the haven package's function read_sas().

```
sasdata <- read_sas("simd.sas")
```

# Reading in Data Using file.choose()

Sometimes students can become overwhelmed and confused by using working directories, and want a simpler way of opening data in R. There is an option that allows us to locate datasets through an interactive window. If we put the function file.choose() into any of the read functions, a window will pop up that will allow us to navigate via point-and-click to a dataset. The one trick is that file.choose() must be inside the correct read dataset format to work. For example, let's open simd2.dta using the file.choose() option and name it filedatadata.

```
filedatadata <- read.dta(file.choose())
```

That worked fine, but if we tried to open the .csv version it would not work.

```
filedatacsv <- read.dta(file.choose())
```

Instead we need to use read.csv for the .csv file version.

```
filedatacsv <- read.csv(file.choose())
```

The file.choose() function works for most file types, but I still recommend using the working directory option.

# Reading in Data from RStudio

A final option for reading in data to R is to use RStudio's Import Dataset function/option in the Environment window. When we click on it a box opens that allows us to select datasets in five different formats. After we click on a data format type, a new window pops open that guides us through finding and reading in the data. However, we need to pay close attention to how the data is separated. Most R users do not use the Import Dataset function, but it can be particularly useful if we are unsure of the formatting of our dataset(s).

![](bbox=[0.103, 0.893, 0.153, 0.953])