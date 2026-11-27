Chapter 2. If the variable receiving the value is an integer and the value being assigned to it is a floating-point number, the value will be truncated before being stored in the variable. This means everything after the decimal point will be discarded.

```
int num;
double num = 3.75;
num = y;
// int is assigned 3
// y remains 3.75
```

If the variable receiving the value has a higher data type than the value being assigned to it, there is no problem.

In the following statement, assume that area is a long int, while length and width are both int:

```
area = length * width;
```

Because length and width are both an int, they will not be converted to any other data type. The result of the multiplication, however, will be converted to long so it can be stored in area.

# 3.4 Explicit Type Conversion

CONCEPT: Type casting allows you to explicitly perform data type conversion.

A type cast expression lets you manually promote or demote a value. The general format of a type cast expression is

```
static_cast<Type>(Value)
```

where value is a variable or literal value that you wish to convert and Type is the data type you wish to convert it to. Here is an example of code that uses a type cast expression:

```
double number = 3.7;
int val;
```