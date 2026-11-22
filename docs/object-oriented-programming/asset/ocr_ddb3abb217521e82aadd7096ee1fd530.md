```
cout<<"The length in third object: ";
length3.display();
}
```

# Output:

```
The length in first object: 20
The length in second object: 100
The length in third object: 120
```

The operator function, Distance operator +(Distance &obj2), is taking one argument of the reference of the class type. This function is invoked when the compiler encounters the following code snippet:

```
length3 = length1+length2;
```

The compiler treats the preceding code snippet same as the following code snippet:

```
length3 = length1.operator+(length2);
```

In the preceding code snippet, the length1 object generates a call to the operator function to which the length2 operator is passed. The function performs its operation as defined and returns the result as an object which is assigned to the length3 object. Therefore, the operator function for overloading binary operator takes only one argument. Let's explore the concept of functions in C++.

# 2.4 Exploring Functions in C++

A function is a group of statements, which performs a specific task. It is a self-contained block of statements, which performs a specific task when executed. A function is used in C++ when you need to execute a group of statements many times in a program. It also separates a group of statements from rest of the code. Use of functions in a program provides flexibility of dividing a large program into manageable modules. This in turn makes the program less error prone. The following syntax is used to declare a function in a program:

```
return_type function_Name (list of argument)
```

In the preceding syntax, the return_type is the datatype that the function returns and function_Name is the name of the function. A list of arguments is passed within the parenthesis as method parameter. A common example of a function is the main() function as shown in the following code snippet:

```
// To display a welcome message.
int main()
{
cout<<"Hello from C++" << endl;
return 0;
}
```