**Question 52**
Out of fgets( ) and gets( ) which function is safe to use?
**Answer**
fgets( ), because unlike fgets( ), gets( ) cannot be told the size of the buffer into which the string supplied will be stored. As a result, there is always a possibility of overflow of buffer.

**Question 53**
To which numbering system can the binary number 1011011111000101 be easily converted to?
**Answer**
Hexadecimal, since each 4-digit binary represents one hexadecimal digit.

**Question 54**
Which bitwise operator is suitable for checking whether a particular bit is on or off?
**Answer**
The & operator.

**Question 55**
Which bitwise operator is suitable for turning off a particular bit in a number?
**Answer**
The & operator.

**Question 56**
Which bitwise operator is suitable for putting on a particular bit in a number?
**Answer**
The | operator.

**Question 57**
What is the type of compare in the following code segment?
```c
typedef int (*functop )( char *, char * )
functop compare ;
```