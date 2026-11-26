# Explanation

The purpose of this program is not to demonstrate SAS character functions. That is why the functions in this program are not printed in **bold** as they are in all the other programs in this book. Let's look at each of the character variables created in this DATA step. To see the storage length for each of the variables in data set EXAMPLE1, let's run PROC CONTENTS. Here is the program:

# Program 1.2: Running PROC CONTENTS to determine storage lengths

```
title "PROC CONTENTS for Data Set EXAMPLE1";
proc contents data=example1 varnum;
run;
```

The VARNUM option requests the variables to be in the order that they appear in the SAS data set, rather than the default, alphabetical order. The output is shown next:

| # | Variable | Type | Len |
|---|---|---|---|
| 1 | Group | Char | 8 |
| 2 | String | Char | 3 |
| 3 | Left | Char | 5 |
| 4 | Right | Char | 5 |
| 5 | Sub | Char | 8 |
| 6 | Rep | Char | 200 |

First, GROUP is read using list input. No informat is used, so SAS will give the variable the default length of 8. Since STRING is read with an informat, the length is set to the informat width of 3. LEFT and RIGHT are both created with an assignment statement. Therefore the length of these two variables are equal to the number of characters between the quotes. In this program, single quotes are used to create LEFT and RIGHT. The program would produce the same result if double quotes were used. In most cases, you can use either single or double quotes to create a character constant. Note that if a variable appears several times in a DATA step, its length is determined by the **first** reference to that variable.

For example, beginning SAS programmers often get in trouble with statements such as:

```
if Sex = 1 then Gender = 'Male';
else if Sex = 2 then Gender = 'Female';
```