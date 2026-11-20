The above expression first assigns value 2 to variable x then assigns 3, 4 and at last assigns 5 to variable x.

# The Scope Resolution Operator

The Scope Resolution Operator is denoted by double full colon (::). This Operator is mainly used in Object Oriented Programming that accesses the class member data and the class member functions outside from the class. The Scope Resolution Operator is also used to access a global variable in a block where the same name local variable is declared. In a program if two variables have the same identical names but one variable is global throughout the program and the second variable is local to the function or block. The global variable is accessible anywhere in the program except that function or block where the same name local variable is declared. In such a situation the local variable overwrites the global variable. To access the global variable in that function or block where the same name local variable is declared then the Scope Resolution Operator is used. The Scope Resolution Operator is used before the variable name and appends as prefix to the variable. The following syntax of the Scope Resolution Operator is used to access the global variable in a block or function where the same name local variable is declared:

```
::variable_name
```

| Program # 11 |
| --- |
| Write a program that accesses a global variable in that function where the same name local variable is declared. |
| |
| #include<iostream> |
| #include<conio.h> |
| using namespace std; |
| int x = 4; //Global variable x |
| int main() |