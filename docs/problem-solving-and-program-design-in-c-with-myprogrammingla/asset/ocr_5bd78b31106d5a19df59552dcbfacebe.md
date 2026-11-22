# FIGURE 6.13 (continued)

```
return item;
}
```

Sample Run
What is the approximate heating requirement (BTU / degree day ft^2)
of this type of construction?
>> 9
What percent of solar insolation will be converted to usable heat?
>> 60
What is the floor space (ft^2)?
>> 1200
To replace heat loss of 11350800 BTU in the coldest month (month 12)
with available solar insolation of 500 BTU / ft^2 / day, and an
efficiency of 60 percent, use a solar collecting area of 1221 ft^2.

# Functions for Common Fractions

In our next case study, we manipulate numeric data of a type not provided as one
of C's base types. In order to do this, we must write our own functions to perform
operations on common fractions that we take for granted when using types int
and double.

# CASE STUDY Arithmetic with Common Fractions

# PROBLEM

You are working problems in which you must display your results as integer ratios;
therefore, you need to be able to perform computations with common fractions and get
results that are common fractions in reduced form. You want to write a program that
will allow you to add, subtract, multiply, and divide several pairs of common fractions.

# ANALYSIS

Because the problem specifies that results are to be in reduced form, we will need
to include a fraction-reducing function in addition to the computational functions. If
we break the problem into small enough chunks, there should be an opportunity to
reuse code by calling the same function multiple times. The in-depth analysis of the
problem is actually distributed through the development of these functions.