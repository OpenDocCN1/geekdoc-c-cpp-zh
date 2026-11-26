# Program 10.10: Demonstrating the CALL MISSING routine

```
**Primary function: CALL MISSING;
title;
data null;
   input x1-x3 (Char1-Char3) ( : $5.);
   file print;
   put "Values before the CALL:" /
       "(x1-x3) = ( 4.) /
       (Char1-Char3) = ($5.)/;
   call missing(of x1-x3,of Char1-Char3);
   put "Values after the CALL:" /
       "(x1-x3) = ( 4.) /
   datalines;
   1 2 3 a b c
   100 . 200 One Two Three
;
```

As you can see from the following output, this CALL routine sets the value of all of its arguments to a SAS missing value.

```
Values before the CALL:
x1= 1 x2= 2 x3= 3
Char1=a Char2=b Char3=c
Values after the CALL:
x1= . x2= . x3= .
Char1= Char2= Char3=
Values before the CALL:
x1=100 x2= . x3=200
Char1=One Char2=Two Char3=Three
Values after the CALL:
x1= . x2= . x3= .
Char1= Char2= Char3=
```