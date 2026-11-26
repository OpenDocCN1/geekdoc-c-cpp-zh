
## Syntax

```
COMPGED (string-1, string-2 <,maxcost> <,'modifiers'>)
```

string-1 is any SAS character value.

string-2 is any SAS character value.

maxcost, if specified, is the maximum cost that will be returned by the COMPGED function. If the cost computation results in a value larger than maxcost, the value of maxcost will be returned.

The following modifiers, placed in single or double quotation marks, can be used with COMPGED:

- i or I ignore case.
- l or L remove leading blanks.
- n or N remove quotation marks from any argument that is an n-literal and ignore case.
- An n-literal is a string in quotation marks, followed by an 'n', useful for non-valid SAS names.
- : (colon) truncate the longer string to the length of the shorter string.

Note: If multiple modifiers are used, the order of the modifiers is important. They are applied in the same order as they appear.

## Examples

| String1 | String2 | Function | Returns |
|---|---|---|---|
| SAME | SAME | COMPGED (STRING1, STRING2) | 0 |
| case | CASE | COMPGED (STRING1, STRING2) | 500 |
| case | CASE | COMPGED (STRING1, STRING2, 'I') | 0 |
| case | CASE | COMPGED (STRING1, STRING2, 999, 'I') | 0 |
| Ron | Run | COMPGED (STRING1, STRING2) | 100 |

## Program 1.36: Using the COMPGED function with a SAS n-literal

```
***Primary function: COMPGED;
options validvarname=any;
data n_literal;
  String1 = 'Invalid#n';
  String2 = 'Invalid';
  Comp1 = compged(String1,String2);
  Comp2 = compged(String1,String2,'n');
run;
title "Listing of Data Set N_LITERAL";
proc print data=n_literal noobs;
run;
```

## Explanation

This program demonstrates the use of the COMPGED function with a SAS n-literal. Starting with SAS 7, SAS variable names could contain characters not normally allowed in SAS names. The system option VALIDVARNAME is set to ANY, and the name is placed in quotation marks, followed by the letter N. Using the n modifier (which strips quotation marks and the 'n' from the string) and the colon modifier (which truncates the longer string to the length of the shorter string) results in a value of 0 for the variable COMP2. See the following listing:

Listing of Data Set N_LITERAL

| String1 | String2 | Comp1 | Comp2 |
|---|---|---|---|
| 'Invalid#n' | Invalid | 310 | 0 |

## Function: COMPLEV

### Purpose:

To compute the similarity between two strings, using a method called the Levenshtein edit distance. It is similar to the COMPGED function except that it uses less computer resources but may not do as good a job of matching misspelled names.

### Syntax:

```
COMPLEV(string-1, string-2 <,maxcost>
<,'modifiers'>)
```

string-1 is any SAS character value.

string-2 is any SAS character value.

maxcost, if specified, is the maximum cost that will be returned by the COMPLEV function. If the cost computation results in a value larger than maxcost, the value of maxcost will be returned.

modifiers (placed in single or double quotation marks):

- i or I ignore case.
- l or L remove leading blanks.
- n or N remove quotation marks from any argument that is an n-literal and ignore case. An n-literal is a string in quotation marks, followed by an 'n', that is useful for non-valid SAS names.
- : (colon) truncate the longer string to the length of the shorter string.

Note: If multiple modifiers are used, the order of the modifiers is important. They are applied in the same order as they appear.

## Examples

| String1 | String2 | Function | Returns |
|---|---|---|---|
| SAME | SAME | COMPLEV(STRING1, STRING2) | 0 |
| case | CASE | COMPLEV(STRING1, STRING2) | 4 |
| case | CASE | COMPLEV(STRING1, STRING2, 'I') | 0 |
| case | CASE | COMPLEV(STRING1, STRING2, 999, 'I') | 0 |
| Ron | Run | COMPLEV(STRING1, STRING2) | 1 |

## Program 1.37: Demonstration of the generalized edit distance (COMPGED) and Levenshtein edit distance (COMPLEV) functions

```
***Primary Functions: COMPGED and COMPLEV;
title "Demonstrating COMPGED and COMPLEV functions";
data _null_;
   input @1 String1 $char10.
      @11 String2 $char10.;
file print;
put "Function COMPGED";
Distance = compged(String1, String2);
Ignore_case = compged(String1, String2, 'i');
Lead_blanks = compged(String1, String2, 'l');
Case_trunc = compged(String1, String2, ':i');
Max = compged(String1, String2, 250);
put String1= String2= /
    Distance= Ignore_case= Lead_blanks= Case_trunc= Max= /;
put "Function COMPLEV";
Distance = complev(String1, String2);
Ignore_case = complev(String1, String2, 'i');
Lead_blanks = complev(String1, String2, 'l');
Case_trunc = complev(String1, String2, ':i');
Max = complev(String1, String2, 3);
put String1= String2= /
    Distance= Ignore_case= Lead_blanks= Case_trunc= Max= /;
datalines;
SAME, SAME
CASE, case
Longer, Long
abcdef, xyz
lead, lead
;
```

## Explanation

In this program, all the default costs were used, so it was not necessary to call COMPCOST. Notice that the strings were read in with the $CHAR. informat so that leading blanks would be preserved. If you want to use modifiers, you must enter them in quotation marks, in the order you want the modifying operations to proceed. Careful inspection of the following SAS log demonstrates the COMPGED and COMPLEV functions and the effects of the modifiers and the maxcost parameter.

## Output from Program 1.37

```
Demonstrating COMPGED and COMPLEV functions
Function COMPGED
String1=SAME String2=SAME
Distance=0 Ignore_case=0 Lead_blanks=0 Case_trunc=0 Max=0
Function COMPLEV
String1=SAME String2=SAME
Distance=0 Ignore_case=0 Lead_blanks=0 Case_trunc=0 Max=0
Function COMPGED
String1=CASE String2=case
Distance=200 Ignore_case=0 Lead_blanks=200 Case_trunc=0 Max=200
Function COMPLEV
String1=CASE String2=case
Distance=2 Ignore_case=0 Lead_blanks=2 Case_trunc=0 Max=2
Function COMPGED
String1=Longer String2=Long
Distance=100 Ignore_case=100 Lead_blanks=100 Case_trunc=100 Max=100
Function COMPLEV
String1=Longer String2=Long
Distance=2 Ignore_case=2 Lead_blanks=2 Case_trunc=2 Max=2
Function COMPGED
String1=abcdef String2=xyz
Distance=550 Ignore_case=550 Lead_blanks=550 Case_trunc=550 Max=250
Function COMPLEV
String1=abcdef String2=xyz
Distance=6 Ignore_case=6 Lead_blanks=6 Case_trunc=6 Max=3
Function COMPGED
String1=lead String2=lead
Distance=320 Ignore_case=320 Lead_blanks=0 Case_trunc=320 Max=250
Function COMPLEV
String1=lead String2=lead
Distance=3 Ignore_case=3 Lead_blanks=0 Case_trunc=3 Max=3
```

The following program demonstrates how to use CALL COMPCOST in combination with COMPGED and the resulting differences.

## Program 1.38: Changing the effect of the call to COMPCOST on the result from COMPGED

```
***Primary functions: CALL COMPCOST and COMPGED;
title "Program without Call to COMPCOST";
data _null_;
   input @1 String1 $char10.
      @11 String2 $char10.;
   Distance = compged(String1, String2);
   put String1= String2= /
      Distance=;
datalines;
Ron   Run
ABC   AB
;
title "Program with Call to COMPCOST";
data _null_;
   input @1 String1 $char10.
      @11 String2 $char10.;
   if _n_ = 1 then call compcost('append=1',33);
   Distance = compged(String1, String2);
   put String1= String2= /
      Distance=;
datalines;
Ron   Run
ABC   AB
;
```

## Explanation

The first DATA_NULL_ program is a simple comparison of STRING1 to STRING2, using the COMPGED function. The second DATA_NULL_ program makes a call to COMPCOST (note the use of _N_ = 1) before the COMPGED function is used. In the following SAS logs, you can see that the distance in the second observation in the first program is 50, while in the second program it is 33. That is the result of overriding the default value of 50 points for an appending error and setting it equal to 33.

## SAS Log from Program without CALL COMPCOST

```
String1=Ron String2=Run
Distance=100
String1=ABC String2=AB
Distance=50
```

## SAS Log from Program with CALL COMPCOST

```
String1=Ron String2=Run
Distance=100
String1=ABC String2=AB
Distance=33
```

## Function: SOUNDEX

The SOUNDEX function creates a phonetic equivalent of a text string to facilitate fuzzy matching. You can research the details of the SOUNDEX algorithm in the Product Documentation in the Knowledge Base, available at http://support.sas.com/documentation. Briefly, this algorithm makes all vowels equal, along with letters that sound the same (such as C and K). One feature of this algorithm is that the first letters in both words must be the same and to obtain a phonetic match.

For those readers interested in the topic of fuzzy matching, there is an algorithm called NYSIIS, similar to the SOUNDEX algorithm, that maintains vowel position information and allows mismatches on the initial letter. A copy of a macro to implement the NYSIIS algorithm is available on the author pages for this book, located at http://support.sas.com/authors. (Select Ron Cody from the list of authors, find the Functions book, and then click the link Example Code and Data. The NYSIIS macro is included as one of the files you can download.)

In addition, see the SPEDIS, COMPGED, and COMPLEV functions, as well as the COMPCOST CALL routine for alternative matching algorithms.

### Purpose:

To create a phonetic equivalent of a text string. Often used to attempt to match names where there might be some minor spelling differences.

### Syntax:

`SOUNDEX(character-value)`

`character-value` is any SAS character value.
