+   #define AREA 5 * 12.46
+   #define SIZE sizeof(int) + 4
+   #define TWO_PI 2.0 * 3.1415926

Whenever we use expressions for replacement, care should be taken to prevent an unexpected order of evaluation. Consider the evaluation of the equation
ratio = b/A;

where D and A are macros defined as follows:
#define D 45 - 22
#define A 78 + 32

The result of the preprocessor's substitution for D and A is:
ratio = 45-22/78+32;

This is certainly different from the expected expression
(45 - 22)/(78+32)

Correct results can be obtained by using parentheses around the strings as:
#define D (45 - 22)
#define A (78 + 32)

It is a wise practice to use parentheses for expressions used in macro definitions.

As mentioned earlier, the preprocessor performs a literal text substitution, whenever the defined name occurs. This explains why we cannot use a semicolon to terminate the #define statement. This also suggests that we can use a macro to define almost anything. For example, we can use the definitions
#define TEST AND
#define PRINT printf("Very Good. \n");

to build a statement as follows:
TEST AND PRINT

The preprocessor would translate this line to
if(x>y) printf("Very Good. \n");

Some tokens of C syntax are confusing or are error-prone. For example, a common programming mistake is to use the token = in place of the token == in logical expressions. Similar is the case with the token &&.

+   Following are a few definitions that might be useful in building error free and more readable programs:
+   #define EQUALS ==
+   #define AND &&
+   #define OR ||
+   #define NOT_EQUAL !=
+   #define START main() {
+   #define END }
+   #define MOD %

+   #define BLANK_LINE printf("\n");
+   #define INCREMENT ++

An example of the use of syntactic replacement is:
START
...
if(total EQUALS 240 AND average EQUALS 60)
INCREMENT count;
...
END

# Macros with Arguments

The preprocessor permits us to define more complex and more useful form of replacements. It takes the form:
#define identifier(f1, f2, ..., fn) string

Notice that there is no space between the macro identifier and the left parentheses. The identifiers f1, f2, ..., fn are the formal macro arguments that are analogous to the formal arguments in a function definition.

There is a basic difference between the simple replacement discussed above and the replacement of macros with arguments. Subsequent occurrence of a macro is known as a macro call (similar to a function call). When a macro is called, the preprocessor substitutes the string, replacing the formal parameters with the actual parameters. Hence, the string behaves like a template.

A simple example of a macro with arguments is
#define CUBE(x) (x*x*x)

If the following statement appears later in the program:
volume = CUBE(side);

Then the preprocessor would expand this statement to:
volume = (side * side * side);

Consider the following statement:
volume = CUBE(a+b);

This would expand to:
volume = (a+b * a+b * a+b);

which would obviously not produce the correct result. This is because the preprocessor performs a blind text substitution of the argument a+b in place of x. This shortcoming can be corrected by using parentheses for each occurrence of a formal argument in the string.

Example:
#define CUBE(x) ((x) * (x) * (x))

This would result in correct expansion of CUBE(a+b) as:
volume = ( (a+b) * (a+b) * (a+b));