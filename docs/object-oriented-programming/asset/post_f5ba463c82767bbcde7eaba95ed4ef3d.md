
## Q6. How can we access or modify the value of a variable by using pointers in C++ ?

**Ans.** To create and use the pointer, there are two basic steps. Firstly, we declare a pointer variable and then we store the address of a variable in it. Once the memory address of a variable is assigned to the pointer variable, you can directly access the value of that variable by using the * operator. The * operator is also known as the dereference operator. The dereference operator (*) accesses the data stored in the variable pointed by the pointer variable. For example, if MyInt is an integer variable and MyPointer is a pointer that points to the memory address of the MyInt variable, then you can use the *MyPointer pointer to access and change the value of MyInt variable.

## Q7. How can we allocate memory to the pointer variable at run time?

**Ans.** Pointer in C++ can also be used for allocating memory to a variable at run time. When we allocate memory to a variable at run time, it is called dynamic memory allocation. Dynamic allocation allows you to use memory when it is needed. The new operator is provided by C++ to allocate memory dynamically. For example, let's see the following code snippet:

```
int *MyInt = new int;
```

In the preceding code snippet, the MyInt is a pointer variable to which the memory is allocated by using the new operator.

## Q8. What are the increment and decrement operators? How they are used with pointers?

**Ans.** C++ allows arithmetic operations on pointer variables. They are mainly used for fast and accurate manipulation of addresses assigned to the variables of an array. Using the arithmetic operations on pointers, you can move back and forth in the address area referenced by a pointer variable. For this, to move ahead in the address area, the increment (++) operator is used and to move back, the decrement (--) operator is used.

The pointer variable works as an index pointing the address of the variable. When we apply increment (++) operator, then the pointer variable points the next element of an array and the decrement (--) operator is applied for the previous element.

## Q9. What are addition and subtraction operators? How are they affected by the size of variable type?

**Ans.** The addition (+) and subtraction (-) operators increase and decrease the value of a pointer by specific number. Since increment and decrement operators are used to change the memory address one by one, the addition (+) and subtraction (-) operators are used to jump to specific memory at once. For example, if your pointer variable is currently referencing the first element of the array and you want to access fifth element, then you can add 4 to the pointer variable directly and access its fifth element. The addition (+) and subtraction (-) operators changes the value of a pointer according to the size of the specified data type. For example, when we apply addition (+) operator to an integer type pointer variable, then the pointer variable points to the next element after a 4-bytes gap. When the data is a double, float, or a character, then index is moved according to their size.

## Q10. What are functions? How pointers can be used as function arguments?

**Ans.** The function is a set of statements intended to perform specific action. For example, we want to add two numbers and display the sum. In this case, we can create a function (say, Sum) that takes two integer values as a parameter or argument and returns the sum of those values.

In C++, we can use pointers as function arguments as it is useful when we want to reflect the changes made on a variable inside a function body from where the function is called. Passing pointers as arguments is called call-by-reference method. This is in contrast with the call-by-value method where any changes made on the variable inside a function body are not reflected outside the function body.

## Q11. What do you mean by data types? What are the main categories of data types in C++?

**Ans.** Data types are a very important part of any programming language, as you cannot even declare variables without them. The term data type is used to specify the type of variable, which means we have to specify that what kind of data a variable will store. The data type used with a variable name also specifies that how much memory a variable can utilize to store data in it. For example, the long data type in C++ has a size of 4 bytes, that is, a variable of type long can utilize the 4 bytes of memory. Data types in C++ can be divided into the following broad categories:

- Built-in data types
- User-Defined data types
- Derived data types

## Q12. What do you mean by built-in data types?

**Ans.** The C++ compiler supports all built-in data types which are also known as basic or fundamental data types. Except the void data type, all built-in data types have several modifiers, such as signed, unsigned, long, short, applied to the characters and integer data types. The following are the built-in data types in C++:

- Integer type
- Character type
- Floating point type
- Boolean type
- Void

## Q13. What do you mean by user-defined data types?

**Ans.** In C++ you can create and use your own data types; these data types are known as user-defined data types. Some C++ keywords, such as struct, and union are used to create user-defined data types. The following are the user-defined data types that you can create in C++:

- Class: Consists of data (variables) and code (functions) that work on the data.
- Structure: Allows defining if a data construct, which helps store variables of different data types
- Union: Creates a new data construct in which all members share the same memory location.
- Enumeration: Allows you to provide name to the values that a variable of that type can take.

## Q14. What do you mean by derived data types?

**Ans.** The data types that can be created from existing data types are known as derived data types. The following are the derived data types that are available in C++:

- Arrays: Represents a collection of data storage locations, each of which holds the same type of data.

- Pointers: Signifies a variable that stores the memory address of another variable. A pointer is similar to other variables in C++ and needs to be declared before being used.

## Q15. What do you mean by operators in C++?

**Ans.** Operators are symbols that are used to perform operations, such as addition, subtraction, multiplication, or division based on the values stored in various variables. The various operators available in C++ are as follows:

- Unary Operators: Works on a single operand are called Unary operator. The operand on which an unary operator works can be a constant or variable.

- Binary Operators: Works on two operands are called binary operators. Some of the binary operators are Arithmetic operators, Assignment operators, Arithmetic Assignment operators, Relational operators, Logical operators, and Bitwise operators.

- Shift Operators: Shifts the bit pattern to left or right the operand. The operand should be an integral value. C++ supports right shift (>>) and left shift (<<) operators.

- Ternary Operators: Works as an alternative of the if-else statement is known as ternary operator. It is known as ternary operator because it works on three operands.

- Special Operators: Performs operations such as calculating the size of variables, accessing global variables, are known as special operators. The special operators in C++ are the sizeof operator, the comma operator, scope resolution operator, dereferencing operators, and memory management operators.

## Q16. What is function and how many types of functions can be used in C++?

**Ans.** A function is a group of statements that performs a specific task when executed. The two types of functions supported in C++ are as follows:

- 1. Standard library function

- 2. User-defined function

## Q17. What is function prototype?

**Ans.** The signature of a function is called function prototype. In other words, the return type, function name, number and type of arguments passed to the function is collectively called the function prototype or function signature.

## Q18. What is function prototype and what does it provide to the compiler?

**Ans.** In a C++ program, you need to declare a function before providing the definition of the function. This declaration is known as declaring function prototype. In C++, a function prototype specifies function name, function parameters, type of parameters, and function return type, but does not have function body. The body of the function is defined elsewhere in the program. The function prototype directs the compiler about the structure of a function. Therefore, the compiler knows about the prerequisites to call and use the function.
