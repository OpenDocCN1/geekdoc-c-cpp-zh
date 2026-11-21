# Figure 3-5 Input and calculated values formatted with cell styles

![](bbox=[0.3, 0.13, 0.94, 0.46])

# Using Excel Functions

Excel functions can be used in place of long and complicated formulas to simplify your worksheet. Jane wants to compare the estimated yield for this year's crop to historic trends. To make that comparison, you'll work with some Excel functions.

# Understanding Function Syntax

Before you use functions, you should understand the function syntax. Recall that the syntax of an Excel function follows the general pattern

```
FUNCTION(argument1,argument2,...)
```

where FUNCTION is the name of the function, and argument1, argument2, and so forth are arguments used by the function. An argument can be any type of value including text, numbers, cell references, or even other formulas or functions. Not all functions require arguments.

Some arguments are optional and can be included with the function or omitted altogether. Most optional arguments will have default values, so that if you omit an argument value, Excel will automatically apply the default. The convention is to show optional arguments within square brackets along with the argument's default value (if any), as

```
FUNCTION(argument1 [,argument2=value2 ...])
```

where argument1 is a required argument, argument2 is optional, and value2 is the default value for argument2. As you work with specific functions, you will learn which arguments are required and which are optional as well as any default values associated with those optional arguments.

Figure 3-6 describes some of the more commonly used Math, Trig, and Statistical functions and provides the syntax of those functions, including any optional arguments.