
Practically all modern computers use eight bits to represent a single alphanumeric character. More complex character sets (such as Chinese) require 16 bits to represent a single character. The OCTET_LENGTH function counts and returns the number of octets (bytes) in a string. If the string is a bit string, OCTET_LENGTH returns the number of octets you need to hold that number of bits. If the string is an English-language character string (with one octet per character), the function returns the number of characters in the string. If the string is a Chinese character string, the function returns a number that is twice the number of Chinese characters. The following string is an example:

```
OCTET_LENGTH ( 'Beans, lima' )
```

This function returns 11 because each character takes up one octet.

Some character sets use a variable number of octets for different characters. In particular, some character sets that support mixtures of Kanji and Latin characters use escape characters to switch between the two character sets. A string that contains both Latin and Kanji (for example) may have 30 characters and require 30 octets if all the characters are Latin; 62 characters if all the characters are Kanji (60 characters plus a leading and trailing shift character); and 150 characters if the characters alternate between Latin and Kanji (because each Kanji character needs two octets for the character and one octet each for the leading and trailing shift characters). The OCTET_LENGTH function returns the number of octets you need for the current value of the string.

![](img/53aa434bb0522d8a751315156b105fa3_208_0.png)

## CARDINALITY

Cardinality deals with collections of elements such as arrays or multisets, where each element is a value of some data type. The cardinality of the collection is the number of elements that it contains. One use of the CARDINALITY function might be this:

```
CARDINALITY ( TeamRoster )
```

This function would return 12, for example, if there were 12 team members on the roster. TeamRoster, a column in the TEAMS table, can be either an array or a multiset. An array is an ordered collection of elements, and a multiset is an unordered collection of elements. For a team roster, which changes frequently, multiset makes more sense.

## ARRAY_MAX_CARDINALITY

The CARDINALITY function returns the number of elements in the array or multiset that you specify. What it does not tell you is the maximum cardinality that was assigned to that array. There are occasions when you might want to know that. As a result, SQL:2011 has added a new function ARRAY_MAX_CARDINALITY. As you might guess, it returns the maximum cardinality of the array that you specify. There is no declared maximum cardinality for a multiset.

## TRIM_ARRAY

Whereas the TRIM function trims off the first or last character in a string, the TRIM_ARRAY function trims off the last elements of an array.

To trim off the last three elements of the TeamRoster array, use the following syntax:

```
TRIM_ARRAY (TeamRoster, 3)
```

## ABS

The ABS function returns the absolute value of a numeric value expression.

```
ABS (-273)
```

In this case, the function returns 273.

## MOD

The MOD function returns the modulus of two numeric value expressions.

```
MOD (3,2)
```

In this case, the function returns 1, the modulus of three divided by two.

## LN

The LN function returns the natural logarithm of a numeric value expression.

```
LN (9)
```

Here this function returns something like 2.197224577. The number of digits beyond the decimal point depends on the SQL implementation.

## EXP

The EXP function raises the base of the natural logarithms e to the power specified by a numeric value expression.

```
EXP (2)
```

Here the function returns something like 7.389056. The number of digits beyond the decimal point depends on the SQL implementation.

## POWER

The POWER function raises the value of the first numeric value expression to the power of the second numeric value expression.

```
POWER (2, 8)
```

Here this function returns 256, which is 2 raised to the eighth power.

## SQRT

The SQRT function returns the square root of the value of the numeric value expression.

```
SQRT (4)
```

In this case, the function returns 2, the square root of 4.

## FLOOR

The FLOOR function truncates the numeric value expression to the largest integer not greater than the expression.

```
FLOOR ( 3.141592)
```

This function returns 3.

## CEIL or CEILING

The CEIL or CEILING function augments the numeric value expression to the smallest integer not less than the expression.

```
CEIL ( 3.141592)
```

This function returns 4.

## WIDTH_BUCKET

The WIDTH_BUCKET function, used in online application processing (OLAP), is a function of four arguments, returning an integer between 0 (zero) and the value of the fourth argument plus 1 (one). It assigns the first argument to an equiwidth partitioning of the range of numbers between the second and third arguments. Values outside this range are assigned to either 0 (zero) or the value of the fourth argument plus 1 (one).

For example:

```
WIDTH_BUCKET ( PI , 0 , 10 , 5)
```

Suppose PI is a numeric value expression with a value of 3.141592. The example partitions the interval from zero to 9.999999 ... into five equal buckets, each with a width of two. The function returns a value of 2, because 3.141592 falls into the second bucket, which covers the range from 2 to 3.999999.

## Datetime value functions

SQL includes three functions that return information about the current date, current time, or both. CURRENT_DATE returns the current date; CURRENT_TIME returns the current time; and CURRENT_TIMESTAMP returns (surprise!) both the current date and the current time. CURRENT_DATE doesn’t take an argument, but CURRENT_TIME and CURRENT_TIMESTAMP both take a single argument. The argument specifies the precision for the “seconds” part of the time value that the function returns. (Datetime data types and the precision concept are described in Chapter 2.)

The following table offers some examples of these datetime value functions.

| This Statement | Returns |
| :--- | :--- |
| CURRENT_DATE | 2012-12-31 |
| CURRENT_TIME (1) | 08:36:57.3 |
| CURRENT_TIMESTAMP (2) | 2012-12-31 08:36:57.38 |

The date that CURRENT_DATE returns is DATE type data. The time that CURRENT_TIME (p) returns is TIME type data, and the timestamp that CURRENT_TIMESTAMP (p) returns is TIMESTAMP type data. Because SQL retrieves date and time information from your computer’s system clock, the information is correct for the time zone in which the computer resides.

In some applications, you may want to take advantage of functions that operate on character-type data; to do so, you convert dates, times, or timestamps to character strings. You can perform such a type conversion by using the CAST expression, which I describe in Chapter 9.

## Interval value functions

An interval value function named ABS was introduced in SQL:1999. It’s similar to the ABS numeric value function, but operates on interval-type data rather than numeric-type data. ABS takes a single operand and returns an interval of the identical precision that is guaranteed not to have a negative value. Here’s an example:

```
ABS ( TIME '11:31:00' - TIME '12:31:00' )
```

The result is

```
INTERVAL +'1:00:00' HOUR TO SECOND
```

## Using Advanced SQL Value Expressions

### In This Chapter

- Using the CASE conditional expressions
- Converting a data item from one data type to another
- Saving data-entry time by using row value expressions

SQL is described in Chapter 2 as a *data sublanguage*. In fact, the sole function of SQL is to operate on data in a database. SQL lacks many of the features of a conventional procedural language. As a result, developers who use SQL must switch back and forth between SQL and its host language to control the flow of execution. This repeated switching complicates matters at development time and negatively affects performance at run time.

The performance penalty exacted by SQL's limitations prompts the addition of new features to SQL every time a new version of the international specification is released. One of those added features, the CASE expression, provides a long-sought conditional structure. A second feature, the CAST expression, facilitates data conversion in a table from one type of data to another. A third feature, the row value expression, enables you to operate on a list of values where previously you could operate only on a single value. For example, if your list of values is a list of columns in a table, you can now perform an operation on all those columns by using a very simple syntax.

### CASE Conditional Expressions

Every complete computer language has some kind of conditional statement or command. In fact, most have several kinds. Probably the most common conditional statement or command is the IF...THEN...ELSE...ENDIF structure.
