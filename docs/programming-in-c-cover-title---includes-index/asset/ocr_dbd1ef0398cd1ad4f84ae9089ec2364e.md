# 72. The value of CONST is 100

Explanation:
At the point of usage of CONST, CONST is defined as a macro with 100 as its replacement list. During the preprocessing stage, macro CONST will be replaced by 100. And when the undef directive is encountered, it causes CONST to be no longer defined as a macro name.

# 73. The value of CONST is 100

Explanation:
A preprocessor directive can appear anywhere within a program.

# 74. The value of CONST is 10

Explanation:
A macro can be redefined anywhere in the program. The most recent definition of the macro is considered while expanding the macro. If the redefinition of the macro is not identical, the compiler will issue a warning 'Redefinition of macroname' is not identical'.

# 75. Place code corresponding to version 1

Explanation:
The ifdef directive tests whether a name has been defined as a macro or not. Since VER has already been defined using the define directive, the printf statement that lies between #ifdef-else will be compiled and later on executed.

# 76. Place code corresponding to version 1

Explanation:
#ifdef-else-#endif is a condition compilation directive. The ifdef directive tests whether a name has been defined using the define directive or not. Since VER has already been defined using the define directive, the printf statement that lies between #ifdef-else will be compiled and later on executed. The text that lies between #else-#endif will not be compiled. Hence, there will be no compilation error.

# 77. Place code corresponding to version 1

Explanation:
Since, the constant expression (i.e. VER==1) of the if directive evaluates to true, the statements that lie between #if-else will be compiled and later on executed.

# 78. Compilation error "-l value required in function main"

Explanation:
The constant expression of the if directive is erroneous. A symbolic constant VER is placed on the left side of the assignment operator, and this leads to a compilation error.

# 79. Compilation error "Constant expression required in function main"

Explanation:
Only a constant expression can be used with the if directive. Since a is a variable, a==VER is not a constant expression and cannot be used with the if directive.

# 80. Place code corresponding to version 1

Explanation:
The const qualifier has been used to make a as a qualified constant. Hence, a==VER forms a constant expression and can be used with the if directive.