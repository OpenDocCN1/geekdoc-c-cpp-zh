
## 11.11 Note: Variable Is Uninitialized or Error: Variable Not Found

If you find one of these messages in your SAS log, then SAS is telling you that the variable named in the message does not exist:

```text
NOTE: Variable X is uninitialized.

WARNING: Variable X not found.

ERROR: Variable X not found.
```

Generally, the first time you get one of these messages, it is quite a shock. You may be sure that the variable does exist. After all, you remember creating it. Fortunately, the problem is usually easy to fix once you understand what SAS is telling you.

If the problem happens in a DATA step, then SAS prints the variable-is-uninitialized note, initializes the variable, and continues to execute your program. Normally variables are initialized when they are read (via an INPUT, SET, MERGE, or UPDATE statement) or when they are created via an assignment statement. If you use a variable for the first time in a way that does not assign a value to the variable (such as on the right side of an assignment statement, in the condition of an IF statement, or in a DROP or KEEP option) then SAS tries to fix the problem by assigning a value of *missing* to the variable for all observations. This is very generous of SAS, but it almost never fixes the problem, since you probably don't want the variable to have missing values for all observations.

When the problem happens in a PROC step, the results are more grave. If the error occurs in a critical statement such as a VAR statement, then SAS prints the variable-not-found error and does not execute the step. If the error occurs in a less critical statement such as a LABEL statement, then SAS prints the variable-not-found warning message, and attempts to run the step.

**Example** Here is the log from a program with missing-variable problems in both a DATA and a PROC step:

```text
1    DATA highScores (KEEP = Name Total);
2       INFILE 'c:\MyRawData\TestScores.dat';
3       INPUT StudentID Name $ Score1 Score2;
4       IF Scor1 > 90;
5       Total = Scor1 + Score2;
6    RUN;
NOTE: Variable Scor1 is uninitialized.
NOTE: The data set WORK.HIGHSCORES has 0 observations and 2 variables.
NOTE: DATA statement used (Total process time):
      real time           0.04 seconds
      cpu time            0.03 seconds
7

8    PROC PRINT DATA = highscores;
9    VAR Name Score2 Total;
ERROR: Variable SCORE2 not found.
10   RUN;
NOTE: The SAS System stopped processing this step because of errors.
NOTE: PROCEDURE PRINT used (Total process time):
      real time           0.03 seconds
      cpu time            0.01 seconds
```

In this DATA step, the INPUT statement reads four variables: StudentID, Name, Score1, and Score2. But a misspelling in the subsetting IF statement causes SAS to initialize a new variable named Scor1. Because Scor1 has missing values, none of the observations satisfies the subsetting IF, and the data set HIGHSCORES is left with zero observations.

In the PROC PRINT, the VAR statement requests three variables: Name, Score2, and Total. Score2 did exist but was dropped from the data set by the KEEP= option in the DATA statement. That KEEP= option kept only two variables, Name and Total. As a result, SAS prints the variable-not-found error message, and does not execute the PROC PRINT.

### Possible causes

Common ways to “lose” variables include

- misspelling a variable name
- using a variable that was dropped at some earlier time
- using the wrong data set
- committing a logic error, such as using a variable before it is created

If the source of the problem is not immediately obvious, a look at the properties of the data set can often help you figure out what is going on. You can examine the properties of a data set using the Properties window or PROC CONTENTS. The Properties window (discussed in section 1.12) and PROC CONTENTS (discussed in section 2.21) give you information about what is in a SAS data set including variable names.

## 11.12 SAS Truncates a Character Variable

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_334_0.png)

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_334_1.png)

Sometimes you may notice that some, or all, of the values of a character variable are truncated. You may be expecting “peanut butter” and get “peanut b” or “chocolate ice cream” and get “chocolate ice.” This usually happens when you use IF statements to create a new character variable, or when you are using list-style input and you have values longer than eight characters.

All character variables have a fixed length determined by one of the following methods.

**INPUT statement** If a variable’s values are read from a raw data file, then the length is determined by the INPUT statement. If you are using list-style input, then the length defaults to 8. If you are using column or formatted input, then the length is determined by the number of columns, or informat. The following shows examples of INPUT statements that read values for the variable Food and the resulting lengths of Food:

| INPUT statement | Length of Food |
| --- | --- |
| INPUT Food $; | 8 |
| INPUT Food $ 1-10; | 10 |
| INPUT Food $15.; | 15 |

**Assignment statement** If you are creating the variable in an assignment statement, then the length is determined by the first occurrence of the new variable name. For example, the following program creates a variable, Status, whose values are determined by the Temperature variable:

```sas
DATA summer;
   SET temps;
   IF Temperature > 100 THEN Status = 'Hot';
   ELSE Status = 'Cold';
RUN;
```

Because the word Hot has three characters and that is the first statement which uses the variable, Status has a length of 3. Any other values for that variable would be truncated to three characters (Col instead of Cold, for example).

**LENGTH statement** The LENGTH statement in a DATA step defines variable lengths and, if it comes before the INPUT or assignment statement, will override either of the previous two methods of determining length. The following LENGTH statement sets the length of the Status variable to 4 and the Food variable to 15:

```sas
LENGTH Status $4 Food $15;
```

**ATTRIB statement** You can also assign variable lengths in an ATTRIB statement in a DATA step where you can associate formats, informats, labels, and lengths to variables in a single statement. Always place the LENGTH option before a FORMAT option in an ATTRIB statement to ensure that the variables are assigned proper lengths. For example, the following statement assigns the character variable Status a length of 4 and the label Hot or Cold:

```sas
ATTRIB Status LENGTH = $4 LABEL = 'Hot or Cold';
```

**Example**  The following example shows what can happen if you let SAS determine the length of a character variable (in this case, using the assignment statement method). You have the following data for a consumer survey of car color preferences. Age is followed by sex (coded as 1 for male and 2 for female), annual income, and preferred car color (yellow, gray, blue, or white):

```text
19 1 14000 Y
45 1 65000 G
72 2 35000 B
31 1 44000 Y
58 2 83000 W
```

You want to create a new variable, AgeGroup, which has these values: Teen for customers under 20, Adult for ages 20 through 64, and Senior for those 65 and over. In the following program, a series of IF-THEN/ELSE statements create AgeGroup:

```sas
DATA carsurvey;
  INFILE 'c:\MyRawData\Cars.dat';
  INPUT Age Sex Income Color $;
  IF Age < 20 THEN AgeGroup = 'Teen';
    ELSE IF Age < 65 THEN AgeGroup = 'Adult';
      ELSE AgeGroup = 'Senior';
RUN;
PROC PRINT DATA = carsurvey;
TITLE 'Car Color Survey Results';
RUN;
```

The following results of the PROC PRINT show how the values of AgeGroup are truncated to four characters—the number of characters in Teen.

### Car Color Survey Results

| Obs | Age | Sex | Income | Color | AgeGroup |
|-----|-----|-----|--------|-------|----------|
| 1   | 19  | 1   | 14000  | Y     | Teen     |
| 2   | 45  | 1   | 65000  | G     | Adul     |
| 3   | 72  | 2   | 35000  | B     | Seni     |
| 4   | 31  | 1   | 44000  | Y     | Adul     |
| 5   | 58  | 2   | 83000  | W     | Adul     |

The addition of a LENGTH statement in the DATA step, as follows, would eliminate the truncation problem:

```sas
DATA carsurvey;
  INFILE 'c:\MyRawData\Cars.dat';
  INPUT Age Sex Income Color $;
  LENGTH AgeGroup $6;   <-- Highlighted line
  IF Age < 20 THEN AgeGroup = 'Teen';
    ELSE IF Age < 65 THEN AgeGroup = 'Adult';
      ELSE AgeGroup = 'Senior';
RUN;
```
