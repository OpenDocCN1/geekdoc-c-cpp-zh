then what is the syntax for selecting the first exam score of the student (that is, for selecting element 0 of the examScore member of student)? The dot operator is a binary (two-operand) operator; its left operand denotes a struct variable, and its right operand is a member name:

```
StructVariable.MemberName
```

The [] operator is a unary (one-operand) operator; it comes immediately after an expression denoting an array:

```
Array[IndexExpression]
```

Therefore, the expression

```
student
```

denotes a struct variable; the expression

```
student.examScore
```

denotes an array; and the expression

```
student.examScore[0]
```

denotes an integer—the integer located in element 0 of the student.examScore array.

With arrays of structs or class objects, you must once again make sure that the [] and . operators are in the proper positions. Given the declaration

```
StudentRec gradeBook[150];
```

we can access the gpa member of the first element of the gradeBook array with the following expression:

```
gradeBook[0].gpa
```

The index [0] is correctly attached to the identifier gradeBook because gradeBook is the name of an array. Furthermore, the expression

```
gradeBook[0]
```

denotes a struct, so the dot operator selects the gpa member of this struct.

# Multidimensional Arrays

Errors made while working with multidimensional arrays usually fall into two major categories: index expressions that are out of order and index range errors.

Suppose we were to expand the rock group program to accommodate ten rock groups and four levels. Let's declare the votes array as

```
int votes[4][10];
```

The first dimension represents the levels, and the second represents the rock groups. An example of the first kind of error—incorrect order of the index expressions—would be to print out the votes array as follows: