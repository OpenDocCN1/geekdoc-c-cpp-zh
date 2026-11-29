# 3.12 Using Shortcuts for Lists of Variable Names

While writing SAS programs, you will often need to write a list of variable names. If you only have a handful of variables, you might not feel a need for a shortcut. But if, for example, you need to define an array with 100 elements, you might be a little grumpy after typing in the 49th variable name knowing you still have 51 more to go. You might even think, “There must be an easier way.” Well, there is.

You can use an abbreviated list of variable names almost anywhere you can use a regular variable list. In functions, abbreviated lists must be preceded by the keyword OF (for example, SUM(OF Cat8 - Cat12)). Otherwise, you simply replace the regular list with the abbreviated one.

**Numbered range lists** Variables which start with the same characters and end with consecutive numbers can be part of a numbered range list. The numbers can start and end anywhere as long as the number sequence between is complete. For example, the following INPUT statement shows a variable list and its abbreviated form:

| Variable list | Abbreviated list |
| --- | --- |
| `INPUT Cat8 Cat9 Cat10 Cat11 Cat12;` | `INPUT Cat8 - Cat12;` |

**Name range lists** Name ranges depend on the internal order, or position, of the variables in the SAS data set. This is determined by the order of appearance of the variables in the DATA step. For example, given the following DATA step, the internal variable order would be Y A C H R:

```
```
DATA example;
   INPUT y a c h r;
   b = c + r;
RUN;
```
```

To specify a name range list, put the first variable, then two hyphens, then the last variable. The following PUT statements show the variable list and its abbreviated form using a named range:

| Variable list | Abbreviated list |
| --- | --- |
| `PUT y a c h r b;` | `PUT y -- b;` |

If you are not sure of the internal order, you can find out using PROC CONTENTS with the POSITION option. The following program will list the variables in the permanent SAS data set DISTANCE sorted by position:

```
```
LIBNAME mydir 'c:\MySASLib';
PROC CONTENTS DATA = mydir.distance POSITION;
RUN;
```
```

Use caution when including name range lists in your programs. Although they can save on typing, they may also make your programs more difficult to understand and debug.

**Name prefix lists** Variables which start with the same characters can be part of a name prefix list, and can be used in some SAS statements and functions. For example:

| Variable list | Abbreviated list |
| --- | --- |
| `DogBills = SUM(DogVet,DogFood,Dog_Care);` | `DogBills = SUM(OF Dog:);` |