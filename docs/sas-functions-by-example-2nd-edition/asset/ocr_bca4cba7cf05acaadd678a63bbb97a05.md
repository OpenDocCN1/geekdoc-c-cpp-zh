# Chapter 14

# SAS File I/O Functions

+   Introduction 371
+   Functions That Determine if SAS Data Sets Exist, and That Open and Close Files 373
+   EXIST 373
+   OPEN 374
+   CLOSE 375
+   Functions That Return SAS Data Set Characteristics 375
+   ATTRC 375
+   ATTRN 377
+   DSNAME 379
+   Functions That Return Variable Information 381
+   VARFMT 381
+   VARLABEL 382
+   VARLEN 383
+   VARNAME 384
+   VARNUM 385
+   VARTYPE 386

# Introduction

The functions in this chapter address SAS data sets. There are functions to determine the number of observations in a data set, the number of character and numeric variables, and the formats and labels associated with each variable. You can readily obtain much of the same information produced by PROC CONTENTS by using these functions.

If you need to obtain SAS variable information, the V functions are also available and may be more convenient to use. See Chapter 15, "Variable Information Functions."