Suppose PI is a numeric value expression with a value of 3.141592. The example partitions the interval from zero to 9.999999 ... into five equal buckets, each with a width of two. The function returns a value of 2, because 3.141592 falls into the second bucket, which covers the range from 2 to 3.999999.

# Datetime value functions

SQL includes three functions that return information about the current date, current time, or both. CURRENT_DATE returns the current date; CURRENT_TIME returns the current time; and CURRENT_TIMESTAMP returns (surprise!) both the current date and the current time. CURRENT_DATE doesn’t take an argument, but CURRENT_TIME and CURRENT_TIMESTAMP both take a single argument. The argument specifies the precision for the “seconds” part of the time value that the function returns. (Datetime data types and the precision concept are described in Chapter 2.)

The following table offers some examples of these datetime value functions.

| This Statement | Returns |
| :--- | :--- |
| CURRENT_DATE | 2012-12-31 |
| CURRENT_TIME (1) | 08:36:57.3 |
| CURRENT_TIMESTAMP (2) | 2012-12-31 08:36:57.38 |

The date that CURRENT_DATE returns is DATE type data. The time that CURRENT_TIME (p) returns is TIME type data, and the timestamp that CURRENT_TIMESTAMP (p) returns is TIMESTAMP type data. Because SQL retrieves date and time information from your computer’s system clock, the information is correct for the time zone in which the computer resides.

In some applications, you may want to take advantage of functions that operate on character-type data; to do so, you convert dates, times, or timestamps to character strings. You can perform such a type conversion by using the CAST expression, which I describe in Chapter 9.

# Interval value functions

An interval value function named ABS was introduced in SQL:1999. It’s similar to the ABS numeric value function, but operates on interval-type data rather than numeric-type data. ABS takes a single operand and returns an interval of the identical precision that is guaranteed not to have a negative value. Here’s an example:

```
ABS ( TIME '11:31:00' - TIME '12:31:00' )
```

The result is

```
INTERVAL +'1:00:00' HOUR TO SECOND
```