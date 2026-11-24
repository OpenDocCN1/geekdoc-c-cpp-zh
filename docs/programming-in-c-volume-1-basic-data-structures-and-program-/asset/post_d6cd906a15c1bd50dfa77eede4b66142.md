
Solutions above may not be preferable for many of us, but is there a better way to meet these requirements in C? The answer is affirmative: the preprocessing directives we are going to introduce now are the solution.

### 6.1.1 Preprocessing

What is preprocessing? It is a simple concept. When we write C programs, we can include some compilation instructions in the source code to tell the compiler how the program should be compiled. When the program is compiled, these instructions are executed before the compilation of source code. Hence, these instructions are also called preprocessing directives. See Figure 6.1 for the process of compiling source code into executable files.

![](img/772f8aeccce60322b21dbce7b9119810_273_0.png)

Figure 6.1: The process of compiling source code into executable files.

### 6.1.2 Preprocessing directives

Preprocessing directives are defined by the American National Standards Institute C standard. They include macro definition, file inclusion, and conditional compilation. See Figure 6.2 for their corresponding keywords.

| Type | Keyword |
| :--- | :--- |
| Macro definition | #define, #undef |
| File inclusion | #include |
| Conditional compilation | #if, #ifdef, #else, #elif, #endif |

Figure 6.2: Preprocessing directives.

We can see from these keywords that all preprocessing directives start with the "#" sign, whose scope extends to the first newline symbol after it. In essence, its scope is one logical line. If a directive is too long in actual programs, the logical line can be divided into multiple physical lines using "\". Compilers can recognize these lines before compilation and process them as a single logical line.

In fact, preprocessing directives are not statements in C, but they enhance the power of C programming. Reasonable use of these makes programs we write more natural to read, modify, port, and debug. For example, we can adopt the modularization approach to divide a system into multiple relatively independent function modules based on user requirements and functionality design by using file inclusion directives. Besides, conditional compilation directives enable us to compile programs into different versions to accommodate different requirements without modifying the rudimentary code. The code reuse rate is thus increased. Note that we should not add semicolons after preprocessing directives. Preprocessing directives are not C statements and the end of their scope is the end of a logical line.

## 6.2 Macro definition

### 6.2.1 Simple macro definition

Sometimes, a constant is used in multiple places in a program and its value may be updated as needed during testing. A convenient way to do this is to use a dedicated symbol and assign a value to the symbol when defining it. In this way, we can simply modify the value in the definition to update all occurrences of the constant rather than updating every one of them. This prevents us from leaving one occurrence unchanged and creating a bug in the program. What we have just described is the purpose of using macro definitions. In short, the macro definition is essentially text replacement of the source code done before compilation.

The syntax of a simple macro definition is shown in Figure 6.3, where define is the keyword of macro definition directive, < macro name > is an identifier, and < string > can be a constant, an expression or a formatted sequence.

```
#define <macro name> <string>
```

Figure 6.3: Syntax of simple macro definition.

- Note:
  - (1) The source code will be checked before compilation. Whenever a macro name is encountered, it is replaced with the string specified in the macro definition. The compilation will not be started until all replacements are completed.
  - (2) The replacement process is called macro replacement in American National Standards Institute C.
  - (3) We usually use capital letters for macro names in C programs. This helps us find macro replacements when reading a program and avoids confusion between macro names and normal identifiers. Because a macro name is essentially an identifier, spaces are not allowed in it. Moreover, it must be a combination of letters, numbers, and underscores with the exception that the first character must not be a number.
  - (4) Good programming habits are beneficial. It is recommended to put shared macro definitions at the beginning of a header file and use them through file inclusion with #include directive. Modularization makes functionalities of files clearer. It is also easier to modify these definitions later.

Let us take a look at how macro definitions work through some examples.

```
Example 6.1 Example of macros 1
Use a sequence to replace the identifier.

#define MAX 128
int main(void)
{
    int max_value=MAX;
    return 0;
}
```

[Analysis]
A macro MAX is defined in this example, which corresponds to 128. When the compiler processes this program, it replaces the MAX in the source code with 128. In other words, the actual code that will be compiled is "int max_value = 128". It is worth noting that this is merely text replacement. No variable assignment is done in this process. Variable MAX never existed in the program. It is equivalent to use "Find + Replace" to find MAX and replace it with 128 in a text editor.

```
Example 6.2 Example of macros 2
Use a sequence to replace the identifier.

#define TRUE 1
#define FALSE 0
printf("%d %d %d", FALSE, TRUE, TRUE+1);
Output:
0 1 2
```

[Analysis]
The output arguments of printf are provided by macro replacement. The printf statement is replaced with printf("%d %d %d", 0, 1, 1+1) before compilation. It is worth noting that pre-processing directives does not generate code or participate in code execution. They are simply a porter of code. Hence, the actual computation of 1 + 1 will be done in the compilation phase.

### Example 6.3 Example of macros 3

The most common use of macros is defining names for constants.

[Analysis]
The following code uses macro MAX_SIZE as the length of the array.
#define MAX_SIZE 100
float balance[MAX_SIZE];

### Example 6.4 Example of macros 4

Macro replacement is only done for identifiers. Values in strings are not replaced.

[Analysis]
A macro definition and statements using it are shown in Figure 6.4.

![](img/772f8aeccce60322b21dbce7b9119810_276_0.png)

Figure 6.4: Macro in a string.

The first E_MS is an identifier, thus it is replaced with the corresponding string. The second E_MS is a string wrapped in double quotation marks, thus it is not replaced. Beginners may feel confused about the difference and make a mistake when programming.

Furthermore, this example shows that we can define a macro if an output statement with the same format, like the first E_MS above, is used multiple times in a program. In this way, we do not have to write the same code again and again; therefore, it is less likely to output incorrectly formatted contents due to typos. Also, we only need to update the definition if we want to change the format.

### 6.2.2 Macro definitions with parameters

We have introduced simple macro definitions, which are merely text replacement. Now we are going to learn a more complex macro definition: macro definition with parameters.

Macro definitions with parameters are more abstract and universal. We can define parameters in macros in a way similar to how we use parameters in function definitions and pass arguments when calling functions. The syntax of macro definition with parameters is shown in Fig. 6.5, where:

```
#define <macro name>(<parameter list>) <macro body>
```

Fig. 6.5: Syntax of macro with parameters.

- (1) <macro name> is again an identifier.
- (2) The number of parameters in the parameter list can be one or more. When there are multiple parameters, they are separated by commas.
- (3) <macro body> is the string for replacement, which is an expression consisting of parameters in the parameter list.

![](img/772f8aeccce60322b21dbce7b9119810_277_0.png)

The definition of macro SUB was an abstraction of subtraction a-b. In contrast to macro definitions without parameters, a and b here are used as parameters, because we do not know their values when defining the macro. Arguments we pass in when doing text replacement determine their values. Isn’t it similar to function
