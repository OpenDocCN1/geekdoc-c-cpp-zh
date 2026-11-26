
Raymond Albert (732)235-4444
Steven J. Foster (201)567-9876
Jose Romero (516)593-2377

```
title "Names and Phone Numbers in Alphabetical Order (by Last Name)";
proc report data=first_names last nowd;
columns Name Phone Last_name;
define Last_name / order noprint width=20;
define Name / display 'Name' left width=20;
define Phone / display 'Phone Number' width=13 format=$13.;
run;
```

## Explanation

It is easy to extract the last name by using a -1 as the second argument of the SCAN function. A negative value for this argument results in a scan from right to left. Here is the output from the REPORT procedure:

| Name | Phone Number |
| --- | --- |
| Raymond Albert | (732)235-4444 |
| Steven J. Foster | (201)567-9876 |
| Jose Romero | (516)593-2377 |
| Jeff W. Snooker | (908)782-4382 |

## CALL SCAN

The SCAN CALL routine is similar to the SCAN function. The CALL routine returns a position and length of the nth word (to be used, perhaps, in a subsequent SUBSTR function) rather than the actual word itself.

### Function: CALL SCAN

**Purpose:** To break up a string into words, where **words** are defined as the characters separated by a set of specified delimiters, and to return the starting position and the length of the nth word.

Starting with SAS 9.2, the CALL routine allows you to supply modifiers (the same ones used with the function).

### Syntax:

```
CALL SCAN(char-value, n, position, length
<, 'delim' ><,'modifiers'>)
```

char-value is any SAS character value.

n is the nth "word" in the string. If n is greater than the number of words,
the SCAN CALL routine returns a value of 0 for position and length.
If n is negative, the scan proceeds from right to left.

position is the name of the numeric variable to which the starting
position in the char-value of the nth word is returned.

length is the name of a numeric variable to which the length of the nth
word is returned.

delim is an optional argument that represents a character or list of
characters that are to be treated as delimiters. If it is omitted, the default
delimiters for ASCII environments are as follows:

```
blank . < ( + & ! $ * ) ; ^ - / , % |
```

For EBCDIC environments, the default delimiters are as follows:

```
blank . < ( + | & ! $ * ) ; ¬ - / , % | ¢
```

If you specify any delimiters, only those delimiters will be active. Delimiters
are slightly different in ASCII II and EBCDIC systems.

modifiers is a character value that specifies one or more modifiers. The
list of modifiers and their meaning is identical to the ones used with the
SCAN function.

Some of the modifiers simply add to the delimiter list (such as all lowercase
letters). Some of the modifiers change the way the function works. For
example, the m modifier specifies that multiple delimiters plus delimiters at
the beginning or end of the string are to be treated as individual delimiters.

### Examples

For these examples, STRING1 = "ABC DEF GHI" and
STRING2 = "ONE?TWO THREE+FOUR|FIVE".

| Function | Position | Length |
| :--- | :--- | :--- |
| CALL SCAN(STRING1,2,POSITION,LENGTH) | 5 | 3 |
| CALL SCAN(STRING1,-1,POSITION,LENGTH) | 9 | 3 |
| CALL SCAN(STRING1,3,POSITION,LENGTH) | 0 | 0 |
| CALL SCAN(STRING2,1,POSITION,LENGTH) | 1 | 7 |
| CALL SCAN(STRING2,4,POSITION,LENGTH) | 20 | 4 |
| CALL SCAN(STRING2,2,POSITION,LENGTH," ") | 9 | 15 |
| CALL SCAN(STRING1,0,POSITION,LENGTH) | missing | missing |

## Program 1.45: Demonstrating the SCAN CALL routine

```
**Primary function: CALL SCAN;
data words;
   input String $40.;
   Delim = 'Default';
   N = 2;
   call scan(String,N,Position,Length);
   output;
   N = -1;
   call scan(String,N,Position,Length);
   output;
   Delim = '#';
   N = 2;
   call scan(String,N,Position,Length,'#');
   output;
datalines;
ONE TWO THREE
One#Two#Three#Four
;
title "Listing of Data Set WORDS";
proc print data=words noobs;
run;
```

### Explanation

The SCAN routine is called three times in this program, twice with default delimiters and once with the pound sign (#) as the delimiter. Notice that using a negative argument results in a scan from right to left. The output from this program is shown next:

| String | Delim | N | Position | Length |
|---|---|---|---|---|
| ONE TWO THREE | Default | 2 | 5 | 3 |
| ONE TWO THREE | Default | -1 | 9 | 5 |
| ONE TWO THREE | # | 2 | 0 | 0 |
| One#Two Three*Four | Default | 2 | 5 | 4 |
| One#Two Three*Four | Default | -1 | 16 | 4 |
| One#Two Three*Four | # | 2 | 6 | 35 |

## Program 1.46: Using CALL SCAN to count the words in a string

```
**Primary function: CALL SCAN;
data count;
   input String $40.;
   do i = 1 to 99 until (Length eq 0);
      call scan(String,i,Position,Length);
   end;
   Num_words = i-1;
   drop Position Length i;
datalines;
ONE TWO THREE
ONE TWO
ONE
;
title "Listing of Data Set COUNT";
proc print data=count noobs;
run;
```

### Explanation

Note that the COUNTW function will accomplish this task directly—we are using CALL SCAN here as an illustration of how this CALL routine works.

When the value of the second argument in the CALL SCAN routine is greater than the number of words in a string, both the position and length values are set to 0. Here, the CALL routine is placed in a DO loop, which iterates until the routine returns a value of 0 for the length. The number of words is, therefore, one fewer than this number. Here is the listing:

| String | Num_words |
| :--- | :--- |
| ONE TWO THREE | 3 |
| ONE TWO | 2 |
| ONE | 1 |

## Functions That Substitute Letters or Words in Strings

TRANSLATE can substitute one character for another in a string. TRANWRD can substitute a word or several words for one or more words. TRANWRD is especially useful in such tasks as address standardization.

### Function: TRANSLATE

**Purpose** To exchange one character value for another. For example, you might want to change values 1-5 to the values A-E.

**Syntax:** `TRANSLATE (character-value, to-1, from-1 <,... to-n, from-n>)`

`character-value` is any SAS character value.

`to-n` is a single character or a list of character values.

`from-n` is a single character or a list of characters.

Each character listed in `from-n` is changed to the corresponding value in `to-n`. If a character value is not listed in `from-n`, it will be unaffected. (Most SAS programmers consider the order of the second two arguments (`from` and `to`) to be in reverse order.)

### Examples

In these examples, CHAR = "12X45", ANS = "Y".

| Function | Returns |
|---|---|
| TRANSLATE (CHAR,"ABCDE","12345*") | "ABXDE" |
| TRANSLATE (CHAR,'A','1','B','2','C','3','D','4','E','5') | "ABXDE" |
| TRANSLATE (ANS,"10","YN") | "1" |

## Program 1.47: Converting values of '1','2','3','4', and '5' to 'A','B','C','D', and 'E' respectively

```
**Primary function: TRANSLATE;

data multiple ;
   input Ques : $1. @8;
   Ques = translate(Ques,'ABCDE','12345*');
datalines;
1 4 3 2 5
5 3 4 2 1
;
title "Listing of Data Set MULTIPLE";
proc print data=multiple noobs;
run;
```

### Explanation

In this example, you want to convert the character values of 1-5 to the letters A-E. The two arguments in this function seem backwards to this author. You would expect the order to be "from-to" rather than the other way around. I suppose others at SAS felt the same way, since a more recent function, TRANWRD (next example), uses the "from-to" order for its arguments. While you could use a format along with a PUT function to do this translation, the TRANSLATE function is more compact and easier to use in cases like this. A listing of data set MULTIPLE follows:

| Ques |
|------|
| A |
| D C |
| B C B E |
| E C D B |
| A |

## Program 1.48: Converting the values "Y" and "N" to 1's and 0's

```
***Primary functions: TRANSLATE, UPCASE
***Other functions: INPUT;

data yes_no;
   length Char $ 1;
   Input Char @@;
   x = input(
      translate(
         upcase(Char),'01','NY'),1.);
datalines;
N Y n y A B 0 1
;
title "Listing of Data Set YES_NO";
proc print data=yes_no noobs;
run;
```

### Explanation

This rather silly program was written mainly to demonstrate the TRANSLATE and UPCASE functions. A couple of IF statements, combined with the UPCASE function in the DATA step, would probably be more straightforward. In this program, the UPCASE function converts lowercase values of "n" and "y" to their uppercase equivalents. The TRANSLATE function then converts the N's and Y's to the characters "0" and "1," respectively. Finally, the INPUT function does the character to numeric conversion. Note that the data values of "1" and "0" do not get translated, but do get converted to numeric values. As you can see in the following listing, the program does get the job done.
