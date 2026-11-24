# 7. A function need not be declared, if it is defined before it is called.

The following function declarations are valid:

+   1. add(); //\<Return type and parameter list are not present
+   2. int add(int,int); //\<int is the return type and int is the parameter-type list
+   3. int *add(int,float); //\<int is the return type and int, float is the parameter-type list
+   4. int add(int a, int b); //\<Parameter list contains the names of parameters, i.e. a and b
+   5. int add(int,int b); //\<Combination of abstract and complete parameter declaration

The following function declarations are not valid:

+   1. int add(int a, float a); //\<Both the parameter names are the same
+   2. int add$sub(int, int); //\<Name of the function is not valid as it contains the special character $
+   3. int add(int a,b); //\<Shorthand declaration of parameters is not allowed
+   4. int add(int a, int b) //\<The declaration is not terminated with a semicolon

Function prototypes (i.e. function declarations) are important and their necessity can be seen from two different perspectives

+   1. **User perspective** It tells the user how to use a pre-defined or library function.¹ It tells the user the number of parameters along with their types that a function expects and its return type. This is necessary and sufficient information for a user to use a function. For example, consider the following function prototype: int add(int,int); It tells the function add expects two integers and returns the result as an integer. With all this information, the user will be able to use the function add. Function prototype does not provide any information about how the functionality is implemented by the function. We have been able to use the printf function in the previous chapters because we know its prototype. The prototype of the printf function is available in the header file stdio.h. We do not know anything about how printing functionality is implemented by the printf function.

+   2. **Compiler perspective** It allows the compiler to perform type checking. By type checking the compiler ensures that while making a function call, the user provides the correct number and the correct type of arguments. If the number of arguments is not the same as the number of parameters or if their types are not compatible with the types of parameters provided in the function declaration, the compiler issues an error message.

If some of the parameters are provided with default arguments, the number of arguments in a function call can be lesser than the number of parameters.