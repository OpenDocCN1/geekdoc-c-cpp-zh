Q23. What are the increment and decrement operators in C++ ?
A. ++ and -
B. ++ and --
C. * + and &
D. There is no such term.
Ans. Option B is correct.

# Short Answers Questions

Q1. Explain the relationship between pointers and memory management.
Ans. When we declare a variable, we do not consider its memory location in the system. It is the task of operating system to allocate an appropriate amount of memory and keep track of such memory location. At times, when we need to use the memory address of a variable, we use a special type of variable that is a pointer variable. By using a pointer variable, we can directly access the memory address of a variable as well as its value to which it (pointer variable) points to. Moreover, we also allocate and de-allocate memory to the pointer dynamically for the optimum use of available memory. The data type of the pointer variable depends on the data type of that variable, whose address is stored in it.

Q2. Explain objects by giving some examples.
Ans. An object is a pattern (instance) of a class. For example, Maruti Zen and Tata Indica are objects of the car class. An object represents a real world entity as well as a programming entity. Professors, doctors, and students are examples of real world entities; whereas, hardware and software components of a computer, constants, variables are examples of programming entities. An object has the following three main characteristics:

+   - It has a state
+   - It may or may not display a behavior
+   - It has a unique identity

Q3. What is a function signature?
Ans. A function signature is a combination of the following:

+   - The number of parameters in the function.
+   - The data types of the parameters.
+   - The order of the data types of the parameters.

Note that the return type of a function is not a part of the function signature.

Q4. What is function overloading?
Ans. Function overloading is the process of using the same name for two or more functions. Each redefinition of a function must use different types of function signatures. In function overloading, when you have multiple functions with the same name, the compiler identifies the function based on the parameters passed to the function.

Q5. How the data members of an object can be initialized dynamically by using constructors?
Ans. In C++, object's data members can be dynamically initialized during runtime, even after their creation. The dynamic initialization of the data members of an object is performed by using overloaded constructors. It provides flexibility of using different forms of data at runtime depending upon the user's need.