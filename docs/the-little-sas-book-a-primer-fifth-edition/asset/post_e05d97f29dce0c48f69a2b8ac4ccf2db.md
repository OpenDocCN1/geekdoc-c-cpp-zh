
The output from PROC CONTENTS is like a table of contents for your data set:

## The CONTENTS Procedure

| Data Set Name | WORK.FUNNIES | Observations | 4 |
|---|---|---|---|
| Member Type | DATA | Variables | 5 |
| Engine | V9 | Indexes | 0 |
| Created | Monday, March 19, 2012 09:23:43 PM | Observation Length | 40 |
| Last Modified | Monday, March 19, 2012 09:23:43 PM | Deleted Observations | 0 |
| Protection | | Compressed | NO |
| Data Set Type | | Sorted | NO |
| Label | Comics Character Data | | |
| Data Representation | WINDOWS_32 | | |
| Encoding | wlatin1 Western (Windows) | | |

| Engine/Host Dependent Information | |
|---|---|
| Data Set Page Size | 4096 |
| Number of Data Set Pages | 1 |
| First Data Page | 1 |
| Max Obs per Page | 101 |
| Obs in First Data Page | 4 |
| Number of Data Set Repairs | 0 |
| Filename | C:\Users\Lora\AppData\Local\Temp\SAS Temporary Files\funnies_sas7bdat |
| Release Created | 9.0301M0 |
| Host Created | W32_VSPro |

| | Variable | Type | Len | Format | Informat | Label |
|---|---|---|---|---|---|---|
| 5 | DoB | Num | 8 | WORDDATE18. | MMDDYY8. | Date of birth |
| 3 | Height | Num | 8 | | | Height in inches |
| 1 | Id | Num | 8 | | | Identification no. |
| 2 | Name | Char | 8 | | | |
| 4 | Weight | Num | 8 | | | Weight in pounds |

The output starts with information about your data set and then describes each variable.

- **For the data set**
  - Data set name
  - Number of observations
  - Number of variables
  - Date created
  - Data set label (if any)

- **For each variable**
  - Type (numeric or character)
  - Length (storage size in bytes)
  - Format for printing (if any)
  - Informat for input (if any)
  - Variable label (if any)

See section 6.11 for more information on data set options.
Sections 4.6 and 4.7 discuss standard SAS formats more thoroughly.

## CHAPTER 3

> “Contrariwise,” continued Tweedledee, “if it was so, it might be; and if it were so, it would be; but as it isn’t, it ain’t. That’s logic.”

LEWIS CARROLL

From Alice Through the Looking Glass by Lewis Carroll. Public domain.

### Working with Your Data

- 3.1 Creating and Redefining Variables 74
- 3.2 Using SAS Functions 76
- 3.3 Selected SAS Character Functions 78
- 3.4 Selected SAS Numeric Functions 80
- 3.5 Using IF-THEN Statements 82
- 3.6 Grouping Observations with IF-THEN/ELSE Statements 84
- 3.7 Subsetting Your Data 86
- 3.8 Working with SAS Dates 88
- 3.9 Selected Date Informats, Functions, and Formats 90
- 3.10 Using the RETAIN and Sum Statements 92
- 3.11 Simplifying Programs with Arrays 94
- 3.12 Using Shortcuts for Lists of Variable Names 96

### 3.1 Creating and Redefining Variables

If someone were to compile a list of the most popular things to do with SAS software, creating and redefining variables would surely be near the top. Fortunately, SAS is flexible and uses a common sense approach to these tasks. You create and redefine variables with assignment statements using this basic form:

```
variable = expression;
```

On the left side of the equal sign is a variable name, either new or old. On the right side of the equal sign may appear a constant, another variable, or a mathematical expression. Here are examples of these basic types of assignment statements:

| Type of expression | Assignment statement |
| --- | --- |
| numeric constant | `Qwerty = 10;` |
| character constant | `Qwerty = 'ten';` |
| a variable | `Qwerty = OldVar;` |
| addition | `Qwerty = OldVar + 10;` |
| subtraction | `Qwerty = OldVar - 10;` |
| multiplication | `Qwerty = OldVar * 10;` |
| division | `Qwerty = OldVar / 10;` |
| exponentiation | `Qwerty = OldVar ** 10;` |

Whether the variable Qwerty is numeric or character depends on the expression that defines it. When the expression is numeric, Qwerty will be numeric; when it is character, Qwerty will be character.

When deciding how to interpret your expression, SAS follows the standard mathematical rules of precedence: SAS performs exponentiation first, then multiplication and division, followed by addition and subtraction. You can use parentheses to override that order. Here are two similar SAS statements showing that a couple of parentheses can make a big difference:

| Assignment statement | Result |
| --- | --- |
| `x = 10 * 4 + 3 ** 2;` | `x = 49` |
| `x = 10 * (4 + 3 ** 2);` | `x = 130` |

While SAS can read expressions with or without parentheses, people often can’t. If you use parentheses, your programs will be a lot easier to read.

## Example

The following raw data are from a survey of home gardeners. Gardeners were asked to estimate the number of pounds they harvested for four crops: tomatoes, zucchini, peas, and grapes.

| Name | Col 1 | Col 2 | Col 3 | Col 4 |
| --- | --- | --- | --- | --- |
| Gregor | 10 | 2 | 40 | 0 |
| Molly | 15 | 5 | 10 | 1000 |
| Luther | 50 | 10 | 15 | 50 |
| Susan | 20 | 0 | . | 20 |

This program reads the data from a file called Garden.dat, and then modifies the data:

```
* Modify homegarden data set with assignment statements;
DATA homegarden;
   INFILE 'c:\MyRawData\Garden.dat';
   INPUT Name $ 1-7 Tomato Zucchini Peas Grapes;
   Zone = 14;
   Type = 'home';
   Zucchini = Zucchini * 10;
   Total = Tomato + Zucchini + Peas + Grapes;
   PerTom = (Tomato / Total) * 100;
RUN;
PROC PRINT DATA = homegarden;
   TITLE 'Home Gardening Survey';
RUN;
```

This program contains five assignment statements. The first creates a new variable, Zone, equal to a numeric constant, 14. The variable Type is set equal to a character constant, home. The variable Zucchini is multiplied by 10 because that just seems natural for zucchini. Total is the sum for all the types of plants. PerTom is not a genetically engineered tomato but the percentage of harvest which were tomatoes. The report from PROC PRINT contains all the variables, old and new:

### Home Gardening Survey

| Obs | Name | Tomato | Zucchini | Peas | Grapes | Zone | Type | Total | PerTom |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Gregor | 10 | 20 | 40 | 0 | 14 | home | 70 | 14.2857 |
| 2 | Molly | 15 | 50 | 10 | 1000 | 14 | home | 1075 | 1.3953 |
| 3 | Luther | 50 | 100 | 15 | 50 | 14 | home | 215 | 23.2558 |
| 4 | Susan | 20 | 0 | . | 20 | 14 | home | . | . |

Notice that the variable Zucchini appears only once because the new value replaced the old value. The other four assignment statements each created a new variable. When a variable is new, SAS adds it to the data set you are creating. When a variable already exists, SAS replaces the original value with the new one. Using an existing name has the advantage of not cluttering your data set with a lot of similar variables. However, you don't want to overwrite a variable unless you are really sure you won't need the original value later.

The variable Peas had a missing value for the last observation. Because of this, the variables Total and PerTom, which are calculated from Peas, were also set to missing and this message appeared in the log:

> NOTE: Missing values were generated as a result of performing an operation
> on missing values.

This message is a flag that often indicates an error. However, in this case it is not an error but simply the result of incomplete data collection.¹

¹ If you want to add only non-missing values, you can use the SUM function discussed in section 11.7.

### 3.2 Using SAS Functions

Sometimes a simple expression, using only arithmetic operators, does not give you the new value you are looking for. This is where functions are handy, simplifying your task because SAS has already done the programming for you. All you need to do is plug the right values into the function and out comes the result—like putting a dollar in a change machine and getting back four quarters.

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_92_0.png)

SAS has hundreds of functions in general areas including:

- Character
- Character String Matching
- Date and Time
- Descriptive Statistics
- Distance
- Financial

- Macro
- Mathematical
- Probability
- Random Number
- State and ZIP Code
- Variable Information

The next two sections give a sample of the most common SAS functions.

Functions perform a calculation on, or a transformation of, the arguments given in parentheses following the function name. SAS functions have the following general form:

```sas
function-name(argument, argument, ...)
```

All functions must have parentheses even if they don’t require any arguments. Arguments are separated by commas and can be variable names, constant values such as numbers or characters enclosed in quotation marks, or expressions. The following statement computes Birthday as a SAS date value using the function MDY and the variables MonthBorn, DayBorn, and YearBorn. The MDY function takes three arguments, one each for the month, day, and year:

```sas
Birthday = MDY(MonthBorn, DayBorn, YearBorn);
```

Functions can be nested, where one function is the argument of another function. For example, the following statement calculates NewValue using two nested functions, INT and LOG:

```sas
NewValue = INT(LOG(10));
```

The result for this example is 2, the integer portion of the natural log of the numeric constant 10 (2.3026). Just be careful when nesting functions that each parenthesis has a mate.

Example Data from a pumpkin carving contest illustrate the use of several functions. The contestants' names are followed by their age, type of pumpkin (carved or decorated), date of entry, and the scores from five judges:

| Name | Age | Type | Date | Judge 1 | Judge 2 | Judge 3 | Judge 4 | Judge 5 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Alicia Grossman | 13 | c | 10-28-2012 | 7.8 | 6.5 | 7.2 | 8.0 | 7.9 |
| Matthew Lee | 9 | D | 10-30-2012 | 6.5 | 5.9 | 6.8 | 6.0 | 8.1 |
| Elizabeth Garcia | 10 | C | 10-29-2012 | 8.9 | 7.9 | 8.5 | 9.0 | 8.8 |
| Lori Newcombe | 6 | D | 10-30-2012 | 6.7 | 5.6 | 4.9 | 5.2 | 6.1 |
| Jose Martinez | 7 | d | 10-31-2012 | 8.9 | 9.5 | 10.0 | 9.7 | 9.0 |
| Brian Williams | 11 | c | 10-29-2012 | 7.8 | 8.4 | 8.5 | 7.9 | 8.0 |
