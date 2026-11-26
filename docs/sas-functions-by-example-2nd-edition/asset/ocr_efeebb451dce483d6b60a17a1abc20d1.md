```
Listing of CAT_AND_MOUSE

Text
The Cat in the hat
There are two cat cats in this line

New_text       Match  R_length  Trunc  N_of_ changes
The Mouse in the hat   1       42      0      1
There are two Mouse Mouses in this line 1 44 0 2
```

# Program 2.12: Demonstrating the use of capture buffers with PRXCHANGE

```
**Primary functions: PRXPARSE, CALL PRXCHANGE;
data capture;
if n_ = 1 then Return = prxparse("S/(\w+) (\w+)/$2 $1/");
retain Return;
input String $20.;
call prxchange(Return,-1,String);
datalines;
Ron Cody
Russell Lynn
;
title "Listing of Data Set CAPTURE";
proc print data=capture noobs;
run;
```

# Explanation

The regular expression specifies one or more word characters, followed by one or more blanks (the first capture buffer), followed by one or more word characters (the second capture buffer). In the substitute portion of the regular expression, the $1 and $2 expressions refer to the first and second capture buffer, respectively. So, by placing the $2 before the $1, the two words are reversed, as shown here.

```
Listing of Data Set CAPTURE

Return   String
1        Cody Ron
1        Lynn Russell
```