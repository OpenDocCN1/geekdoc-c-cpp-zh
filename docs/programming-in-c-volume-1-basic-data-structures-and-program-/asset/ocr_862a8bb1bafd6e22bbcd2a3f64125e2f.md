| Name | Value |
| :--- | :--- |
| sizeof( a ) | 4 |
| a | 6 |
| # &a | 0x0018ff44 |

*Annotations: Variable storage size -determined by variable type; Variable value -controlled by programmers; Variable address -address of storage unit.*

# Figure 3.9: Key elements of variables.

# Example 3.3 Definition and initialization of variables

Several cases of variable definition and initialization are listed in Figure 3.10. Analyze the attributes of these variables according to their definition and initial value.

| Row | Variable definition | Variable name | Content of storage unit | Length of storage unit |
| :--- | :--- | :--- | :--- | :--- |
| 1 | int sum ; | sum | | sizeof(int) |
| 2 | int sum=16 ; | sum | 16 | sizeof( sum ) |
| 3 | long m, n = 12 ; | m | | sizeof(m) |
| | | n | 12 | sizeof( n ) |
| 4 | double x=23.568, y; | x | 23.568 | sizeof(double) |
| | | y | | sizeof( y ) |
| 5 | char ch1='a',ch2=66; | ch1 | 97 | sizeof( char ) |
| | | ch2 | 66 | sizeof( ch2 ) |

*Callouts: What value is in the storage unit n when it is not initialized? Why is the value in the storage unit 97 when we initialize variable ch1 with 'a'?*

# Figure 3.10: Example of variable definition and initialization.

# [Analysis]

In Figure 3.10, the column "content of the storage unit" records the value stored in the storage unit when the variable is defined. This value can be changed as needed during the execution of programs. Note that these variables are all defined inside a function.

On the third row, we define two long integer m and n, where m is not initialized and n is initialized to 12.

On the fourth row, we define two real numbers x and y. To figure out the size of the storage unit for a variable, we can simply put the variable name or variable type inside parentheses of size of operator.

On the fifth row, we define two character variables ch1 and ch2, where ch1 is initialized to character literal a. However, the value stored in its storage unit is 97 instead of a, why is this the case? This is because characters are stored in computers after being encoded in C environment. ASCII value for character a is exactly decimal number 97.

What is stored in the storage unit if we don't initialize the variable then? In contrast to locker compartments that are empty when not being used, a storage unit not in use still has data in it. However, it is an arbitrary number, which is meaningless to programmers.