# 57. Linker errors "Undefined symbol _var" & "Undefined reference to _static_function"

# Explanation:

The identifiers var and static function defined in the source file two.c will have internal linkage because the storage class specifier static has been used. The identifier with an internal linkage can be used only within the same translation unit in which it is defined and not across multiple translation units. Thus, the usage of the identifiers var and static function in the source file one.c cannot be resolved with the static definition of identifiers var and static function made in the source file two.c. Also, no other definition of the identifiers var and static function is available. Hence, the usage of the identifiers var and static_function remains unresolved and leads to a linker error.

# 58. Linker errors "Multiple definition of _var" & "Multiple definition of _function"

# Explanation:

Since the identifiers var and function are defined in the source file one.c in the file/global scope, they will have external linkage. No other definition of these identifiers with external linkage should be present in the same translation unit. In other translation units, there can be a definition of the same identifiers with internal linkage, but not with external linkage, else there will be multiple definition error. In the given piece of code, the identifiers var and function are redefined with external linkage in the source file two.c. Thus, there are multiple definition errors. To rectify the problem, either remove the definitions from the source file two.c or make their linkage internal by using the static storage class specifier. The use of static prevents the clash of definitions made in the source file two.c with the definitions present in the source file one.c.

# 59. First five terms of Fibonacci series are:

11111

# Explanation:

Every time the program control enters a function block, the auto local variables defined (i.e. defined without using static specifier) inside the block and the parameter list of the function are created and initialized. Being local to the function block, these auto variables exist till the program control remains inside the function block. As the program control leaves the function block, all the auto local variables defined inside the function block are destroyed.

In the given piece of code, when the program control enters the block of the function fib_term, the local variables a, b and c are created and the variables a and b are initialized to 0 and 1, respectively. After the execution of the statements c=a+b; a=b; b=c, the value of the variables, a, b and c will be 1, 1 and 1. This value of the variable c is returned using the return statement. As the control leaves the function block, all the local variables i.e. a, b and c are destroyed and the memory occupied by them is freed. The value returned by fib_term function, i.e. 1 is printed in the function main.

When the function fib_term is called again, the local variables a, b and c are created again. The variables a and b are initialized again to 0 and 1, respectively. The whole process mentioned above is repeated and the value of c is computed as 1, which is returned by the function fib_term to the function main. Hence, every time the function fib_term is called, it returns 1.

# 60. First five terms of Fibonacci series are:

12358

# Explanation:

Every time the program control enters a function block, the auto local variables defined (i.e. defined without using static specifier) inside the block and the parameter list of the function are created and initialized. The static variables defined (i.e. defined by using the storage class speci-