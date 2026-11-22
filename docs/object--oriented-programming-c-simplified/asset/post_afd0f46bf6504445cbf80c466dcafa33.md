
- 303. The static storage class is the simplest of the three storage classes in C++; variables of this storage class are assigned memory addresses in the executable program when the program is linked. This use of the term “static” is distinct from but related to the keyword static.

- 304. Static type checking refers to the practice of checking the correct usage of variables of different types during compilation of a program rather than during execution. C++ uses static type checking. See type system for further discussion. Note that this has no particular relation to the keyword static.

- 305. Static typing means determining the exact type of a variable when the program is compiled. It is the default typing mechanism in C++. Note that this has no particular relation to the keyword static, nor is it exactly the same as static type checking. See type system for further discussion.

- 306. std:: is the name of the standard C++ library namespace. This namespace contains the names of all of the functions and variables declared in the standard library.

- 307. Stepwise refinement is the process of developing an algorithm by starting out with a “coarse” solution and “refining” it until the steps are within the capability of the programming language you are using to write a program.

- 308. Storage; synonym for memory.

- 309. A storage class is the characteristic of a variable that determines how and when a memory address is assigned to that variable. C++ has three storage classes: static, auto, and dynamic. Please note that the term storage class has nothing to do with the C++ term class. See static storage class, auto storage class, and dynamic storage class for more details.

- 310. A storage function is a function that stores data for later retrieval by a retrieval function.

- 311. A stream is a place to put (in the case of an ostream) or get (in the case of an istream) characters. Two predefined streams are cin and cout.

- 312. A stream buffer is the area of memory where the characters put into a stream are stored.

- 313. The string class defines a type of object that contains a group of chars; the chars in a string can be treated as one unit for purposes of assignment, I/O, and comparison.

- 314. A stringstream is a type of stream that exists only in memory rather than being attached to an input or output device. It is often used for formatting of data that is to be further manipulated within the program.

- 315. The switch statement is effectively equivalent to a number of if/else statements in a row, but is easier to read and modify. The keyword switch is followed by a selection expression (in parentheses), which specifies an expression that is used to select an alternative section of code. The various alternatives to be considered are enclosed in a set of curly braces following the selection expression. Each alternative is marked off by the keyword case followed by the (constant) value to be matched and a colon.

- 316. Temporary; see temporary variable.

- 317. A temporary variable is automatically created by the compiler for use during a particular operation, such as a function call with an argument that has to be converted to a different type.

- 318. The keyword **this** represents a hidden argument automatically supplied by the compiler in every (non-static) *member function* call. Its value during the execution of any member function is the address of the class object for which the member function call was made.

- 319. To throw an *exception* means to cause an interruption in the normal flow control of a program, usually due to an error condition. An exception can be handled via a *catch* statement in a function that directly or indirectly called the function that threw the exception.

- 320. A *token* is a part of a program that the compiler treats as a separate unit. It's analogous to a word in English, while a *statement* is more like a sentence. For example, string is a token, as are :, ; and (, whereas x = 5; is a statement.

- 321. The keyword **true** is a predefined value representing the result of a conditional expression whose condition is satisfied. For example, in the conditional expression x < y, if x is less than y, the result of the expression will be true.

- 322. The keyword **try** is used to control a block from which an *exception* may be generated. If an exception occurs during execution of that block or any functions within that block, the following *catch* statement will be invoked to handle the exception, assuming that the specification of the catch statement indicates that it is willing to handle such an exception.

- 323. The **type** of an object is the class to which it belongs. The type of a *native variable* is one of the predefined variable types in C++. See *integer variable, floating-point variable,* and *bool* for details on the native types.

- 324. The **type system** refers to the set of rules the language uses to decide how a variable of a given type may be employed. In C++, these determinations are made by the compiler (*static type checking*). This makes it easier to prevent type errors than it is in languages where type checking is done during execution of the program (*dynamic type checking*). Please note that C++ has both static type checking and *dynamic typing*. This is possible because the set of types that are acceptable in any given situation can be determined at *compile time*, even though the exact type of a given variable may not be known until *run time*.

- 325. An **uninitialized variable** is one that has never been set to a known value. Attempting to use such a variable is a logical error that can cause a program to act very oddly.

- 326. An **unqualified name** is a reference to a *member variable* that doesn't specify which object the member variable belongs to. When we use an unqualified name in a *member function*, the compiler assumes that the object we are referring to is the object for which that member function has been called.

- 327. An **unsigned char** is a type of *integer variable*. See *char* for details.

- 328. An **unsigned int** is a type of *integer variable*. See *int* for details.

- 329. An **unsigned long** is a type of *integer variable*. See *long* for details.

- 330. An **unsigned short** is a type of *integer variable*. See *short* for details.

- 331. An **unsigned** variable is an *integer variable* that represents only positive values (and 0). See *char, short, int,* and *long* for details.

- 332. The term user has several meanings in programming. The primary usage in this book is application programmer; however, it can also mean library designer (in the phrase user-defined data type) or even end user.

- 333. A user-defined data type is one that is defined by the user. In this context, user means “someone using language facilities to extend the range of variable types in the language”, or library designer. The primary mechanism for defining a user-defined type is the class.

- 334. A using declaration tells the compiler to import one or more names from a particular namespace into the current namespace. This allows the use of such names without having to explicitly specify the namespace from which they come.

- 335. A value argument is a variable of local scope created when a function begins execution. Its initial value is set to the value of the corresponding argument in the calling function. Changing a value argument does not affect any variable in the calling function. Compare with reference argument.

- 336. A variable is a programming construct that uses a certain part of RAM to represent a specific item of data we wish to keep track of in a program. Some examples are the weight of a pumpkin or the number of cartons of milk in the inventory of a store.

- 337. A vector is a group of variables, each of which can be addressed by its position in the group; each of these variables is called an element. A vector has a name, just as a regular variable does, but the elements do not. Instead, each element has an index that represents its position in the vector.

- 338. A Vec is exactly like a vector except that it checks the validity of the index of an element before allowing access to that element.

- 339. Declaring a function to be virtual means that it is a member of a set of functions having the same signatures and belonging to classes related by inheritance. The actual function to be executed as the result of a given function call is selected from this set of functions dynamically (i.e., at run time) based on the actual type of an object referred to via a base class pointer (or base class reference). This is the C++ dynamic typing mechanism used to implement polymorphism, in contrast to the static typing used for non-virtual functions, where the exact function to be called can be determined at compile time.

- 340. A void return type specifier in a function declaration indicates that the function in question does not return any value when it finishes executing.

- 341. The term vtable is an abbreviation for virtual function address table. It is where the addresses of all of the virtual functions for a given class are stored; every object of that class contains the address of the vtable for that class.

- 342. A while statement is a loop control statement that causes its controlled block to be executed while a specified logical expression is true.

- 343. Worker class: see polymorphic object.

- 344. A year number is an integer value representing the number of years between two dates.

- 345. Zero-based indexing refers to the practice of numbering the elements of an array or vector starting at 0 rather than 1.
