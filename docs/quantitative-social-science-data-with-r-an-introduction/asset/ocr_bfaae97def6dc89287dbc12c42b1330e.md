A final note on both interval- and ratio-level variables is that we can always recode them to make them ordinal or nominal. For example, we might group individuals’ salaries instead of using raw salary amounts. Or we may group countries together by whether they have low, medium, or high unemployment. As researchers, we normally do not want to do this since we lose data and variation, but there are times when it may be expedient.

# Determining Levels of Measurement

Now, let's take a look at some data and figure out the variables’ level of measurement. We will use a 2012 survey about smoking and drug use among English pupils called 2012smokedrugs.dta; notice that the .dta tells us the file is a Stata data file and so we need to use the foreign package to open the data. We will call the dataset drugs to make things simpler.

```
setwd("C:/QSSD/Chapter 5 - Variables & Manipulation/")
getwd()
[1] "C:/QSSD/Chapter 5 - Variables & Manipulation"
library(foreign)
drugs <- read.dta("2012smokedrugs.dta")
```

We can see in the upper right-hand window that the dataset has 7589 observations and 55 variables. Let’s now take a look at the names of the variables using the names() function.

+   names(drugs)
+   [1] "aage"             "aalcobottles7"    "aalcocans?"       "aalcunits?"
+   [2] "abeerbottles7"    "abeerunits7"      "abottlesother7"   "age1115"
+   [9] "age1215"          "age1315"          "aglassliq7"       "aglassother7"
+   [13] "aglasswine7"      "ahalfother7"      "ahalfpints7"      "alargebeer7"
+   [17] "alargeother7"     "apeodrink"        "apints7"          "apintsother7"
+   [21] "apopunits7"       "asmallcans7"      "asmallother7"     "bottles"
+   [25] "cigs7"            "damph"            "dcoke"            "dcrack7"
+   [29] "decstasy"         "dglue"            "dheroin"          "dketamine"
+   [33] "dlsd"             "dmagic"           "dmephed"          "dmethadone"
+   [37] "dother"           "dpop"             "drugocc"          "dtranks"
+   [41] "dusefreq"         "dweed"            "famdrink"         "famsmoke"
+   [45] "free"             "lifediff"         "lifegood"         "liferight"
+   [49] "lifewant"         "lifewell"         "region"           "schyear"
+   [53] "sex"              "truant"           "truant12"

Let’s look at a couple of variables to determine the level of measurement. To do so, we will use the function table(), and it is also necessary to check with the codebook so we know the variables’ value labels. In Chapter 7, we will more extensively investigate this command and others for examining variables, but for now we are just using it to see what the variables look like. First, let’s look at the variable free, which is whether a pupil receives free lunch.