
## Multiple Choice Questions

Q1. Which of the following is not an access specifier in C++ programming?
A. private		B. public
C. protected		D. pointer
Ans. Options C and D are correct.

Q2. Which of the following is not a valid situation for considering an inline function as a normal function?
A. When an inline function is not a recursive function
B. When an inline function contains static variables
C. When an inline function contains the return statement and the return type of the function is void.
D. When an inline function contains a loop construct, switch statement, or goto statement returning a value.
Ans. Option A is correct.

Q3. Which of the following are characteristics of constructors?
A. Constructors are functions but their name must be the same as that of its class name.
B. Constructors do not have return types, therefore, they cannot return values.
C. Constructors can be overloaded.
D. Constructors require explicit call to the new and delete operators when memory allocation is required.
Ans. Options A,B, and C are correct.

Q4. Which of the following is not true about destructors?
A. A destructor is used to destroy an object if the object is not required.
B. A destructor has the same name as that of the class name.
C. A destructor cannot be called explicitly.
D. A destructor's name must be prefixed by the tilde (~) symbol.
Ans. Option C is correct.

Q5. Which of the following is not a characteristic of destructors?
A. Destructor should have public access in the class declaration
B. Destructors can return values
C. Destructors can be virtual
D. Destructors do not take arguments, therefore, they cannot be overloaded
Ans. Option B is correct.

Q6. Which of the following is not true about friend functions?
A. A friend function can be invoked as other normal functions without the help of an object.
B. A friend function cannot access the private data members of a class.
C. A friend function can have the objects as arguments.
D. A friend function is a non-member of a class, and therefore does not get the this pointer.
Ans. Option B is correct.

Q7. Which of the following is a correct function declaration?
A. sum(int a, int b);
B. sum();
C. void sum;
D. void sum(int a, int b);
Ans. The correct answer is D.

Q8. Which of the following keyword is used with a function that does not return a value?
A. int
B. avoid
C. void
D. None of above
Ans. The correct answer is C.

Q9. A function can return:
A. Integer value
B. Double value
C. String value
D. Array
E. All of the above
Ans. The correct answer is E.

Q10. Which out of the following tokens is used to store or represent a specific type of information within a program?
A. Variables
B. Identifier
C. Data types
D. Preprocessor Directives
Ans. Option A is correct.

Q11. Out of the following user-defined types, which type helps you to create a new data construct in which all the members share the same memory location?
A. Class
B. Structure
C. Union
D. Enumeration
Ans. Option C is correct.

Q12. Which of the following data types is created from existing data types?
A. Built-in
B. Derived
C. User-Defined
D. Void
Ans. Option B is correct.

Q13. Which of the following data types allows you to define a data construct that helps in storing variables of different data types?
A. Structure
B. Enumeration
C. Class
D. Union
Ans. Option A is correct.

Q14. Which of the following operators works on a single operand?
A. Shift Operators
B. Unary Operators
C. Ternary Operators
D. Special Operators
Ans. Option B is correct.

Q15. Which of the following operators works as an alternative of the if-else statement?
A. Ternary Operators B. Binary Operators
C. Shift Operators D. Special Operators
Ans. Option A is correct.

Q16. Which of the following operators is used to calculate the size of variables and access global variables?
A. Binary Operators B. Shift Operators
C. Ternary Operators D. Special Operators
Ans. Option D is correct.

Q17. An integer type variable takes _______ bytes of memory to store a value.
A. 1 byte B. 2 bytes
C. 4 bytes D. 8 bytes
Ans. Option C is correct.

Q18. To create and use a pointer, we need to ______ and ______.
A. Declare a pointer variable, store the address of another variable.
B. Declare a pointer variable, initialize it using new keyword.
C. Retrieve address of any variable, create pointer to reference it.
D. Declare any variable, point it to address of another variable.
Ans. Option A is correct.

Q19. The & operator is also known as ____.
A. Pointing operator B. Reference operator
C. Memory operator D. Space operator
Ans. Option B is correct.

Q20. Which operator is used to declare a pointer variable?
A. % (Percentile) B. $ (Dollar)
C. & (And) D. * (Asterisk)
Ans. Option D is correct.

Q21. To declare a pointer variable, the * operator must be placed ____.
A. Before the variable name. B. After the variable name.
C. Before and after both. D. The * operator is not required.
Ans. Option A is correct.

Q22. The & operator is used to ____.
A. Access the memory address of a variable.
B. Access the value of referenced by a pointer variable.
C. Declare a pointer variable.
D. Never used in C++ programming.
Ans. Option A is correct.

Q23. What are the increment and decrement operators in C++ ?
A. ++ and -
B. ++ and --
C. * + and &
D. There is no such term.
Ans. Option B is correct.

## Short Answers Questions

Q1. Explain the relationship between pointers and memory management.
Ans. When we declare a variable, we do not consider its memory location in the system. It is the task of operating system to allocate an appropriate amount of memory and keep track of such memory location. At times, when we need to use the memory address of a variable, we use a special type of variable that is a pointer variable. By using a pointer variable, we can directly access the memory address of a variable as well as its value to which it (pointer variable) points to. Moreover, we also allocate and de-allocate memory to the pointer dynamically for the optimum use of available memory. The data type of the pointer variable depends on the data type of that variable, whose address is stored in it.

Q2. Explain objects by giving some examples.
Ans. An object is a pattern (instance) of a class. For example, Maruti Zen and Tata Indica are objects of the car class. An object represents a real world entity as well as a programming entity. Professors, doctors, and students are examples of real world entities; whereas, hardware and software components of a computer, constants, variables are examples of programming entities. An object has the following three main characteristics:

- It has a state
- It may or may not display a behavior
- It has a unique identity

Q3. What is a function signature?
Ans. A function signature is a combination of the following:

- The number of parameters in the function.
- The data types of the parameters.
- The order of the data types of the parameters.

Note that the return type of a function is not a part of the function signature.

Q4. What is function overloading?
Ans. Function overloading is the process of using the same name for two or more functions. Each redefinition of a function must use different types of function signatures. In function overloading, when you have multiple functions with the same name, the compiler identifies the function based on the parameters passed to the function.

Q5. How the data members of an object can be initialized dynamically by using constructors?
Ans. In C++, object's data members can be dynamically initialized during runtime, even after their creation. The dynamic initialization of the data members of an object is performed by using overloaded constructors. It provides flexibility of using different forms of data at runtime depending upon the user's need.
