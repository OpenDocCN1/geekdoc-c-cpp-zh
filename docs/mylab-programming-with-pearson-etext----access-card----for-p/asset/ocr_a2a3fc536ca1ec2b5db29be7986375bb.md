# # Type Casting

**Division may require the type double**

Recall that 9/2 is integer division and evaluates to 4, not 4.5. If you want division to produce an answer of type double (that is, including the fractional part after the decimal point), then at least one of the two numbers in the division must be of type double. For example, 9/2.0 evaluates to 4.5. If one of the two numbers is given as a constant, you can simply add a decimal point and a zero to one (or both) numbers, and the division will then produce a value that includes the digits after the decimal point.

But what if both of the operands in a division are variables, as in the following?

```
```cpp
int total_candy, number_of_people;
double candy_per_person;
<The program somehow sets the value of total_candy to 9
and the value of number_of_people to 2.
It does not matter how the program does this.>
candy_per_person = total_candy/number_of_people;
```
```

Unless you convert the value in one of the variables total_candy or number_of_people to a value of type double, then the result of the division will be 4, not 4.5 as it should be. The fact that the variable candy_per_person is of type double does not help. The value of 4 obtained by division will be converted to a value of type double before it is stored in the variable candy_per_person, but that will be too late. The 4 will be converted to 4.0 and the final value of candy_per_person will be 4.0, not 4.5. If one of the quantities in the division were a constant, you could add a decimal point and a zero to convert the constant to type double, but in this case both quantities are variables. Fortunately, there is a way to convert from type int to type double that you can use with either a constant or a variable.

In C++ you can tell the computer to convert a value of type int to a value of type double. The way that you write “Convert the value 9 to a value of type double” is

```
```cpp
static_cast<double>(9)
```
```

The notation static_cast<double> is a kind of predefined function that converts a value of some other type, such as 9, to a value of type double, in this case 9.0. An expression such as static_cast<double>(9) is called a type cast. You can use a variable or other expression in place of the 9. You can use other type names besides double to obtain a type cast to some type other than double, but we will postpone that topic until later.

For example, in the following we use a type cast to change the type of 9 from int to double and so the value of answer is set to 4.5:

```
```cpp
double answer;
answer = static_cast<double>(9)/2;
```
```

Type casting applied to a constant, such as 9, can make your code easier to read, since it makes your intended meaning clearer. But type casting applied