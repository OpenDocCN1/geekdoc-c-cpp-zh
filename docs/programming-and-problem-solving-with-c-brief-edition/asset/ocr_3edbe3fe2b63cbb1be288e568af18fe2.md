Memory is allocated and deallocated at block entry and block exit. A local variable may be given static lifetime by using the word static in its declaration. This variable has the lifetime of a global variable but the scope of a local variable.

C++ allows a variable to be initialized in its declaration. For a static variable, the initialization occurs only once—when control first reaches its declaration. An automatic variable is initialized each time control reaches the declaration.

C++ provides two kinds of subprograms, void functions and value-returning functions. A value-returning function is called from within an expression and returns a single result that is used in the evaluation of the expression. For the function value to be returned, the last statement executed by the function must be a Return statement containing an expression of the appropriate data type.

All of the scope rules, as well as the rules about reference and value parameters, apply to both void functions and value-returning functions. It is considered poor programming practice, however, to use reference parameters in a value-returning function definition. Doing so increases the potential for unintended side effects. (An exception is when I/O stream objects are passed as parameters. Other exceptions are noted in later chapters.)

We can use stubs and drivers to test functions in isolation from the rest of a program. They are particularly useful in the context of team-programming projects.

# Quick Check Answers

9.1.1 Global. 9.1.2 When a nested block contains a locally declared identifier with the same name. 9.1.3 Class scope, Local scope, Namespace scope, and Global scope. 9.2.1 Variables declared within the functions are local. In quick, quest and qc. In quick2, quest and forever. 9.2.2 check, quest, and the locally declared qc. 9.2.3 check and qc in the program with forever, are static. The variables Duck1 and the variable quest are local to the function. 9.2.4 Duck2 is local to main. 9.2.5 The variable qc is local to the program in which memory has actually been allocated to it. 9.2.6 A variable whose storage is allocated at block entry and deallocated at block exit. 9.2.7 The duration of the entire program. 9.2.8 An initializer. 9.2.9 Only once. 9.2.10 An automatic variable is initialized each time control enters the block in which it is declared. 9.3.1 They enable a function to change the state of the program through means other than the well-defined interface of parameters. 9.3.2 Any variable that can be accessed in a function other than through its explicitly defined interface among them. 9.3.3 Responsibility 9.3.4 The cin and cout I/O facilities provided by the standard libraries. 9.3.5 Global constants. 9.4.1 A value-returning function. 9.4.2 Using a type name in place of void, and using a Return statement to pass a value back to the caller. 9.4.3 fever = TempCheck(98.6); 9.4.4 one. 9.5.1 The data type of the result returned by a function. 9.4.6 return; and return Expression; 9.5.5 Local variables named x. 9.5.2 The value x is denoted and the leftmost bit in the binary number will be discarded. 9.5.3 unsigned x = -1; 9.5.4 A function's parameters and return values.

# Exam Preparation Exercises

+   1. A function parameter is local to the entire block that is the body of the function. True or false?
+   2. A reference parameter has the same scope as a global variable. True or false?
+   3. A global variable can be referenced anywhere within the program. True or false?
+   4. Function names have global scope. True or false?
+   5. Match the following terms with the definitions given below.

+   a. Scope
+   b. Name precedence
+   c. Scope rules
+   d. Nonlocal identifier