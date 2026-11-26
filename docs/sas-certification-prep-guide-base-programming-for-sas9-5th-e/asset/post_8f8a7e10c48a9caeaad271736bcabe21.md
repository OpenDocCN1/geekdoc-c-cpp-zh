
## Syntax, INDEX function:

```
INDEX(source, excerpt)
```

- source specifies the character variable or expression to search.
- excerpt specifies a character string that is enclosed in quotation marks (").

## Example: Search for Occurrences of a Phrase

Suppose you want to search the values of the variable Job, which lists job skills. You want to create a data set that contains the names of all temporary employees who have word processing experience. The following figure shows a partial output of the Cert.Temp data set.

Figure 14.6 Cert.Temp (partial output)

| Obs | Address | Job |
|---|---|---|
| 1 | 65 ELM DR | word processing |
| 2 | 11 SUN DR | Filing Admin. Duties |
| 3 | 712 HARDWICK STREET | Organizational Dev. Specialist |
| 4 | 5372 WHITEBUD ROAD | Bookkeeping word processing |
| 5 | 11 TALYN COURT | word processing sec. work |
| 6 | 101 HYNERIAN DR | Bookkeeping word processing |
| 7 | 11 RYGEL ROAD | word processing |
| 8 | 121 E. MOYA STREET | word processing sec. work |
| 9 | 1905 DOCK STREET | word processing |
| 10 | 1304 CRESCENT AVE | word processing |

To search for the occurrences of the phrase “word processing” in the values of the variable Job, you write the INDEX function as shown below. Note that the character string is enclosed in quotation marks.

```
index(job,'word processing')
```

To create the new data set, include the INDEX function in a subsetting IF statement. Only those observations in which the function locates the string and returns a value greater than 0 are written to the data set.

```
data work.datapool;
   set cert.temp;
   where index(job,'word processing') > 0;
run;
proc print data=work.datapool;
run;
```

Here is the data set that shows the temporary employees who have word processing experience. The program processed all of the observations in the Cert.Temp data set.

## Output 14.13 Work.DataPool (partial output)

| Obs | Address | Job |
|---|---|---|
| 1 | 65 ELM DR | word processing |
| 2 | 5372 WHITEBUD ROAD | Bookkeeping word processing |
| 3 | 11 TALYN COURT | word processing sec. work |
| 4 | 101 HYNERIAN DR | Bookkeeping word processing |
| 5 | 11 RYGEL ROAD | word processing |
| 6 | 121 E. MOYA STREET | word processing sec. work |
| 7 | 1905 DOCK STREET | word processing |
| 8 | 1304 CRESCENT AVE | word processing |

Note that the INDEX function is case sensitive, so the character string that you search for must be specified exactly as it is recorded in the data set. For example, the INDEX function shown below would not locate any employees who have word-processing experience.

```
index(job,'WORD PROCESSING')
```

## Finding a String Regardless of Case

To ensure that all occurrences of a character string are found, you can use the UPCASE or LOWCASE function with the INDEX function. The UPCASE and LOWCASE functions enable you to convert variable values to uppercase or lowercase letters. You can then specify the character string in the INDEX function accordingly.

```
index(upcase(job),'WORD PROCESSING')
```

```
index(lowcase(job),'word processing')
```

## FIND Function

### Overview of the FIND Function

The FIND function enables you to search for a specific substring of characters within a specified character string.

- The FIND function searches the string, from left to right, for the first occurrence of the substring, and returns the position in the string of the substring's first character.
- If the substring is not found in the string, the FIND function returns a value of 0.
- If there are multiple occurrences of the substring, the FIND function returns only the position of the first occurrence.

### Syntax, FIND function:

```
FIND(string,substring<,modifiers><,startpos> )
```

- string specifies a character constant, variable, or expression that is searched for substrings.
- substring is a character constant, variable, or expression that specifies the substring of characters to search for in string.
- modifiers is a character constant, variable, or expression that specifies one or more modifiers.
- startpos is an integer that specifies the position at which the search should start and the direction of the search. The default value for startpos is 1.

Note: If string or substring is a character literal, you must enclose it in quotation marks.

### Details

The modifiers argument enables you to specify one or more modifiers for the function, as listed below.

- The modifier i causes the FIND function to ignore character case during the search. If this modifier is not specified, FIND searches for character substrings with the same case as the characters in substring.
- The modifier t trims trailing blanks from string and substring.

Here are several facts about modifiers and constants.

- If the modifier is a constant, enclose it in quotation marks.
- Specify multiple constants in a single set of quotation marks.
- Modifier values are not case sensitive.

If startpos is not specified, FIND starts the search at the beginning of the string and searches the string from left to right. If startpos is specified, the absolute value of startpos determines the position at which to start the search. The sign of startpos determines the direction of the search. That is, when startpos is positive, FIND searches from startpos to the right. When startpos is negative, FIND searches from startpos to the left.

## Example: Find Word Processing Jobs in a Data Set

The values of the variable Job are all lowercase. Therefore, to search for the occurrence of word processing in the values of the variable Job, you write the FIND function as shown below. Note that the character substring is enclosed in quotation marks.

```
find(job, 'word processing')
```

To create the new data set, include the FIND function in a subsetting IF statement. Only those observations in which the function locates the string and returns a value greater than 0 are written to the data set.

```
data work.datapool;
   set cert.temp;
   where find(job, 'word processing') > 0;
   run;
   proc print data=work.datapool;
   run;
```

## Output 14.14 Work.DataPool (partial output)

| Obs | Address | Job |
|---|---|---|
| 1 | 65 ELM DR | word processing |
| 2 | 5372 WHITEBUD ROAD | Bookkeeping word processing |
| 3 | 11 TALYN COURT | word processing sec. work |
| 4 | 101 HYNERIAN DR | Bookkeeping word processing |
| 5 | 11 RYGEL ROAD | word processing |
| 6 | 121 E. MOYA STREET | word processing sec. work |
| 7 | 1905 DOCK STREET | word processing |
| 8 | 1304 CRESCENT AVE | word processing |

## UPCASE Function

The UPCASE function converts all letters in a character expression to uppercase.

### Syntax, UPCASE function:

```
UPCASE(argument)
```

argument can be any SAS character expression, such as a character variable or constant.

In this example, the function is placed in an assignment statement in a DATA step. You can change the values of the variable Job in place.

```
data work.upcasejob;
   set cert.temp;
   Job=upcase (Job);
   run;
proc print data=work.upcasejob;
run;
```

The new data set contains the converted values of Job.

## Output 14.15 Work.UpcaseJob (partial output)

| Obs | Address | Job |
|---|---|---|
| 1 | 65 ELM DR | WORD PROCESSING |
| 2 | 11 SUN DR | FILING ADMIN. DUTIES |
| 3 | 712 HARDWICK STREET | ORGANIZATIONAL DEV. SPECIALIST |
| 4 | 5372 WHITEBUD ROAD | BOOKKEEPING WORD PROCESSING |
| 5 | 11 TALYN COURT | WORD PROCESSING SEC. WORK |
| 6 | 101 HYNERIAN DR | BOOKKEEPING WORD PROCESSING |
| 7 | 11 RYGEL ROAD | WORD PROCESSING |
| 8 | 121 E. MOYA STREET | WORD PROCESSING SEC. WORK |
| 9 | 1905 DOCK STREET | WORD PROCESSING |
| 10 | 1304 CRESCENT AVE | WORD PROCESSING |

## LOWCASE Function

The LOWCASE function converts all letters in a character expression to lowercase.

### Syntax, LOWCASE function:

```
LOWCASE(argument)
```

argument can be any SAS character expression, such as a character variable or constant.

In this example, the function converts the values of the variable Contact to lowercase letters.

```
data work.lowercasecontact;
   set cert.temp;
   Contact=lowcase(contact);
   run;
   proc print data=work.lowercasecontact;
   run;
```

## Output 14.16 Work.LowercaseContact (partial output)

![](img/c0b5a0209cdbdb15fcaee0a79962dd9c_283_0.png)

## PROPCASE Function

The PROPCASE function converts all words in an argument to proper case (so that the first letter in each word is capitalized).

### Syntax, PROPCASE function:

```
PROPCASE(argument<,delimiter(s)>)
```

- argument can be any SAS expression, such as a character variable or constant.
- delimiter(s) specifies one or more delimiters that are enclosed in quotation marks. The default delimiters are blank, forward slash, hyphen, open parenthesis, period, and tab.

> Note: If you specify delimiter(s), then the default delimiters are no longer in effect.

- The PROPCASE function first converts all letters to lowercase letters and then converts the first character of words to uppercase.
