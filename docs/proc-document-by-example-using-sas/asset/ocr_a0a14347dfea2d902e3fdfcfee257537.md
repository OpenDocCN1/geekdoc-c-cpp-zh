# Replaying Subsets of Output Objects

SAS 9.3 expanded the reach of the WHERE= option by allowing replaying of any part of an output object. The following are new keywords: _MIN_, MAX_, and _OBS_. These are intended for use only in the WHERE= expression. These new keywords are defined in Table 5.1. Furthermore, these can be used only in the WHERE= option for an output object.

# Table 5.1: Row Subsetting Variables

| Variable | Description |
|---|---|
| _MIN_ | A synonym for the first observation, namely the top row in the output as it appears. _MIN_ always equals 1. |
| _MAX_ | Number of observations in the output object. |
| _OBS_ | Refers to the observation number that you want to print. |
| Variable name | A variable name in the stored output table. For example, BY-group variables used in producing the output table are in this category. |

A visual guide might make this clearer. Display 5.2 shows the definitions in the context of an actual table.

# Display 5.2: Row Subsetting Illustrations

![](bbox=[0.02, 0.41, 0.38, 0.72])

Essentially, subsetting rows of output objects can be done completely analogously with the way you are accustomed to subsetting SAS tables. Note, however, that the dropping of columns is not supported. In order to use this technique, you need to be referring to an output object, and not to a directory. In Program 5.4, the output objects to be replayed are the quantiles for Height from the UNIVARIATE procedure. There are several ways to obtain these pathnames; probably the easiest for short jobs is to use the LIST statement, and then cut and paste the results into your code.

Program 5.5 shows how these pathnames can be obtained.

```
Program 5.5: Replaying the First Row of an Output Object
proc document name=mylib.firstdoc;
title "Replaying Part of an ODS Table";
replay univariate1#bygroup1#Height#1#quantiles
(where=(_obs_ = 1)) / activate;
replay univariate1#bygroup2#Height#1#quantiles
```