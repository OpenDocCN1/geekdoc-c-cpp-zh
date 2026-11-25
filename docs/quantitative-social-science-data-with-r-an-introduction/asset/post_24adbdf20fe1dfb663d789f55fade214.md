
though it will only be a small sample of existent R packages (follow this link to view the universe of packages: https://cran.r-project.org/web/packages/).

There are two things we need to do in order to use the functions from packages: install and activate/load. We install packages using the code `install.packages()`, where we put the name of the package in quotes in the parentheses; this requires us to know the exact name of the package. One package we will make frequent use of throughout this book is called `haven`. This package allows us to read in datasets that are in proprietary software formats such as Stata and SPSS datasets. Let's practise installing packages by installing `haven`.

```
install.packages("haven")
```

The first time we install external packages, RStudio will pop open a window that asks you which package depository (known as a CRAN mirror) you want to download the package from. The convention is to choose the one physically closest to us in order to ensure faster installation. R will then proceed to install the packages while giving us information on the progress of the installation. Normally, we can ignore the progress of the installation, but we should check the last message to make sure there were no errors. After a package has been successfully installed, it will appear in our list of packages in the Packages tab in the lower right-hand window. We only need to install a package once, although we might need or want to update the package by reinstalling.

Once we have installed a package, we need to load or activate it for use during our current session of R. We do this by using the `library()` or `require()` functions, where we include the name of the package we want to load, but we do not need quotes like we did to install the package. Though both functions do the same thing, a main difference between `library()` and `require()` is that `library()` will give you an error message when a package has not been installed, while `require()` just gives you a warning. Hence, it is generally better practice to use `library()`, but different R users have different preferences. Another way to load a package in RStudio is just to click on the little box for the package in the Packages tab list.

```
library(haven)
```

Now that we have loaded the package, all of the functions that are part of the package can be used.

As we progress through this book, and as you engage in your own work, we will install more and more packages and your list of packages in the Packages tab list will get longer and longer. We can scroll down the window to see all the installed packages, but we can also use the `library()` function with nothing in the parentheses to get a full list of installed packages.

![](img/9aa47ac6c15ba4a08fcad06256e9f2c6_31_0.png)

## CONCLUSION

This chapter provides an introduction to R and RStudio: how to get the programs, the layout of RStudio, basic R syntax, and how to install R packages. We have only touched on R and RStudio's functionality in this chapter. Again, there are tons of books, guides, and online resources to expand your knowledge and understanding of the R programming language and options in RStudio.

Instead of having a separate chapter on all different code and functions in R, we will just learn relevant aspects as we progress through the book. It is much more effective and efficient to learn R and statistical functions as needed instead of hitting you with a fire hydrant blast of information.

## APPENDIX: THE MAGIC OF R MARKDOWN

An amazing option in RStudio is a type of document known as R Markdown. The reason we might want to use R Markdown is that it automatically embeds R code and output into a Word document; there are other types of files we can create, but they require additional programs. This allows a seamless integration of text, code, and output into one document. So, instead of writing up a Word document and then copying and pasting in R code and results, R Markdown does it all simultaneously. Not only does R Markdown make it easier to write up results, but it also looks much better. Note that we need to install the rmarkdown package before we can create an R Markdown document.

We start by opening a new file as an R Markdown file instead of an R script file; the suffix of an R Markdown file is .Rmd. When the window pops up, we just select the Word option. We can write our name and the name of the file in the opened window or we can just include it in the starting information at the top of the document. Then we can just write text like we would in Word. To include R code, which will be automatically run by R Markdown, we place the code in a shaded region (known as a chunk) by typing three quotation marks (“”) and then {r, echo=TRUE}, include all the R code we want, and then end the region/section with three more quotation marks.

There are a bunch of options we can put into the opening parentheses (()) to control the R code and the look of code and output in the document. The most basic is echo=TRUE, which means that whatever code is in the shaded region will also be included in the document. So, if we put echo=FALSE then the code will not be in the document and it will just be the R output. We do not need to do anything special to include plots and other graphics, just include the R code that works in our regular R scripts.

When we are ready to create the Word document we just click the Knit icon in the top toolbar. When the Word document opens up we can make additional changes in Word (though it does not save back into your R Markdown file).

You can find more details at http://rmarkdown.rstudio.com.

![](img/9aa47ac6c15ba4a08fcad06256e9f2c6_32_0.png)

### R PACKAGES USED IN THIS CHAPTER

- haven

### R FUNCTIONS USED IN THIS CHAPTER

- as.data.frame() - create new data frame
- getwd() - provide working directory location
- install.packages() - install R packages
- library() - load in R package
- setwd() - set working directory

## ADDITIONAL RESOURCES

Given the plethora of different things one can do with R, there is not one book that includes everything. Pretty much every book that includes R syntax in the text, this one included, provides basics on using R. There are, however, books that focus on using R and many online R resources. Below are a few:

### Books

- Crawley, Michael (2012) *The R Book*, 2nd edition. Chichester: Wiley.
- Gaubatz, Kurt Taylor (2015) *A Survivor's Guide to R: An Introduction for the Uninitiated and the Unnerved*. Los Angeles: Sage. (Available online at Sage Research Methods.)
- Teetor, Paul (2011) *R Cookbook*. Sebastopol, CA: O'Reilly.

### Online

In addition to the following, many of your R-related questions can be answered on user community sites like Stack Overflow.

- Quick-R: https://www.statmethods.net/
- R-bloggers: https://www.r-bloggers.com/

## Chapter Contents

- Primary Data
- Secondary Data
- Other Secondary Data Sources
- Conclusion
- Additional Resources

## FINDING DATA

We often hear prognosticators declaring that we are living in the ‘age of data’. Data is continually running our lives and the volume of data is overwhelming. This is true to some extent – due to the ‘internet of things’, we as individuals are producing enormous daily amounts of data through web activity, mobile phones, Spotify, Netflix, Amazon, Facebook, Twitter, etc. However, there is a critical difference between usable data and data that only highly skilled programmers at the National Security Agency, GCHQ, Google, etc. can decipher. If you are reading this book to learn quantitative social science using R, it is unlikely that you can make sense of the data from the ‘internet of things’, although learning R begins to open pathways to further training in programming and computational methods.

Instead, in QSS, we want data that is usable, manageable, and decipherable. So, while ‘data is everywhere’, there are not necessarily swarms of social science data we can easily obtain. There is no doubt that with every year that passes there are more and more available social science datasets, but do not expect that we can find data on every topic of interest.

This being said, there is a difference between neatly constructed, available secondary datasets and data that is available for us to create primary datasets. More and more data sources are now electronically available which a couple of decades ago only existed on paper; to gather this data it is no longer necessary to physically go to some office or library and plough through lots of pieces of paper. This is most dramatically evident in news media data, such as newspapers, and of government data including election results, economic statistics, and legislative voting. This move to electronic data sources has substantially increased the speed with which social science research can be accomplished and has created a substantial leap in knowledge.

The focus in this book is using secondary social science datasets. Why? Because these datasets allow us not to worry about the process of collecting, validating, and a million other things – in essence, other people have already done the work for us. Instead of concerning ourselves with how data is created, we can concentrate on learning the foundations of QSS through using R. Therefore, our challenge is finding secondary datasets that fit our purpose.

In this chapter, we will get a taste of how one would construct a primary dataset using secondary data sources and briefly note how researchers expedite this process. The bulk of the chapter, though, focuses on locating and downloading secondary datasets from data depositories such as the UK Data Service, ICPSR, and Harvard Dataverse. We will also look at other open data sources such as the World Bank, World Health Organization, and Google.

By the end of this chapter, you should be able to:

- Understand the difference between primary and secondary data
- Understand how we construct ‘contemporary’ primary datasets
- Locate and download secondary datasets from data depositories
- Locate and download secondary data from governments and organisations
- Appreciate the relevance of the ‘open data’ movement

### PRIMARY DATA

Traditionally, we are taught that primary data involves conducting interviews, reading diaries and speeches, conducting focus groups, among other practices; essentially, things we can
