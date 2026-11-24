+   (r) In parameter passing by pointers, the actual parameters in the function call may be variable, or constant
+   (s) In passing arrays to functions, the function call must have the name of the array to be passed without brackets.
+   (t) In passing strings to functions, the actual parameter must be name of the string post-fixed with size in brackets.

+   9.2 Fill in the blanks in the following statements.
+   (a) The parameters used in a function call are called _______
+   (b) A variable declared inside a function is called _______
+   (c) By default, _______ is the return type of a C function.
+   (d) In passing by pointers, the variables of the formal parameters must be prefixed with _______ in their declaration.
+   (e) In prototype declaration, specifying _______ is optional.
+   (f) _______ refers to the region where a variable is actually available for use.
+   (g) A function that calls itself is known as a _______ function.
+   (h) If a local variable has to retain its value between calls to the function, it must be declared as _______.
+   (i) A _______ aids the compiler to check between the actual arguments and its formal ones.
+   (j) A variable declared inside a function by default assumes _______ storage class.

+   9.3 The main is a user-defined function. How does it differ from other user-defined functions?
+   9.4 Describe the two types of passing parameters to functions. When do you prefer to use each of them?
+   9.5 What is prototyping? Why is it necessary?
+   9.6 Distinguish between the following:
+   (a) Actual and formal arguments
+   (b) Global and local variables
+   (c) Automatic and static variables
+   (d) External and global variables
+   (e) & operator and * operator
+   9.7 Explain what is likely to happen when the following situations are encountered in a program.
+   (a) Actual arguments are less than the formal arguments in a function.
+   (b) Data type of one of the actual arguments does not match with the type of the corresponding formal argument.
+   (c) Data type of one of the arguments in a prototype does not match with the type of the corresponding formal parameter in the header line.
+   (d) The order of actual parameters in the function call is different from the order of formal parameters in a function where all the parameters are of the same type.
+   (e) The type of expression used in return statement does not match with the type of the function.
+   9.8 Which of the following function prototype declarations are invalid? Why?
+   (a) int (fun) void;
+   (b) double fun (void);
+   (c) float fun (x, y, n);
+   (d) void fun (void, void);
+   (e) int fun (int a, b);
+   (f) fun (int, float, char);
+   (g) void fun (int a, int &b);

+   9.9 Which of the following header lines are invalid? Why?
+   (a) float average (float x, float y, float z);
+   (b) double power (double a, int n – 1)
+   (c) int product (int m, 10)
+   (d) double minimum (double x; double y;)
+   (e) int mul (int x, y)
+   (f) exchange (int *a, int *b)
+   (g) void sum (int a, int b, int &c)

+   9.10 Find errors, if any, in the following function definitions:
+   (a)
+   {
+   int c;
+   ...
+   return (c);
+   }
+   (b)
+   int abc (int a, int b)
+   {
+   ...
+   }
+   (c)
+   int abc (int a, int b)
+   {
+   double c = a + b;
+   return (c);
+   }
+   (d)
+   void abc (void)
+   {
+   ...
+   return;
+   }
+   (e)
+   int abc(void)
+   {
+   ...
+   ...
+   return;
+   }

+   9.11 Find errors in the following function calls:
+   (a) void xyz ( );
+   (b) xyx ( void );
+   (c) xyx ( int x, int y);
+   (d) xyz ( );
+   (e) yyz ( ) ; xyz ( );

9.12 A function to add two floating point numbers is as follows:
divide (float x, float y