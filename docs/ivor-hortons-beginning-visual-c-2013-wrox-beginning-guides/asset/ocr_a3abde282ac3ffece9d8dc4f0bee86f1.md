# WHAT YOU LEARNED IN THIS CHAPTER

| TOPIC | CONCEPT |
| :--- | :--- |
| The main() function | A C++ program consists of one or more functions and must include a global function called `main()`, which is where execution starts. |
| The function body | The executable part of a function is made up of statements contained between braces. |
| Statements | A statement is terminated by a semicolon and can be spread over several lines. |
| Names | Named objects, such as variables or functions, can have names that consist of a sequence of letters, underscores, and digits, the first of which is a letter or an underscore. Uppercase and lowercase letters are distinguished. |
| Reserved words | Reserved words in C++ are called keywords. You must not use keywords as names for things in your code. |
| Fundamental types | All constants and variables in C++ are of a given type. The fundamental types are `char`, `signed char`, `unsigned char`, `wchar_t`, `short`, `unsigned short`, `int`, `unsigned int`, `long`, `unsigned long`, `long long`, `unsigned long long`, `bool`, `float`, `double`, and `long double`. |
| Declarations | You define the name and type of a variable in a definition statement that ends with a semicolon. You can also specify initial values for variables in a definition. |
| The const modifier | You can protect the value of a variable by using the `const` modifier. This prevents direct modification of the variable within the program. Any attempt to modify a `const` variable will result in a compiler error message. |
| Automatic variables | By default, a variable is automatic, which means that it exists only from the point at which it is declared to the end of the scope in which it is defined, indicated by the first closing brace after its definition. |
| static variables | A variable may be declared as `static`, in which case, it continues to exist for the life of the program. It can be accessed only within the scope in which it was defined. |
| Global variables | Variables can be declared outside of all blocks within a program, in which case, they have global namespace scope. Variables with global namespace scope are accessible throughout a program, except where a local variable exists with the same name as the global variable. Even then, they can still be reached by using the scope resolution operator. |
| Enumerations | An enumeration is a type that you define with a fixed set of values. You should use type-safe enumerations that you define using the keywords `enum class`. |
| Namespaces | A namespace defines a scope where each of the names declared within it is qualified by the namespace name. Referring to names from outside a namespace requires the names to be qualified. You can access individual objects in a namespace from outside the namespace by using the namespace name to qualify the object name. Alternatively, you can supply a `using` declaration for each name from the namespace that you want to reference. |