# # 3.3 Implicit Type Conversion

CONCEPT: When an operands are of different data types, C++ will automatically convert them to the same data type. This can affect the results of mathematical expressions.

If a floating-point value is assigned to an int variable, what will be the variable receive? If an int is multiplied by a float, what data type will the result be? What if a double is divided by an unsigned int? Is there any way of predicting what will happen in these instances? The answer is yes. C++ has a well-defined set of rules governing mathematical operations on variables of different data types. It's helpful to understand these rules to prevent subtle errors from creeping into your programs.

Just like officers in the military, data types are ranked. One data type outranks another if it can hold a larger number. For example, a float outranks an int and a double outranks a float. Table 3-7 lists the data types in order of their rank, from highest to lowest.

# Table 3-7 Data Type Ranking

| Data Type |
|---|
| long double |
| double |
| float |
| unsigned long long |
| unsigned long |
| unsigned int |
| long |
| unsigned short |
| short |
| char |

One exception to the ranking in Table 3-7 is when an int and a long are the same size. In that case,