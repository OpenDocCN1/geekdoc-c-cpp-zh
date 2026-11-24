# Outputs and Explanations to Code Snippets

# 36. HelloReaders!!

14 characters printed

# Explanation:

The printf function call is a valid expression. The printf function returns an integer value equal to the number of characters it prints. Hence, printf("Hello") prints hello and returns 5. Similarly, printf("Readers!!") prints Readers!! and returns 9. The values returned by the printf functions are summed up and the final value is assigned to the integer variable a. The value of a is printed by the next printf statement.

# 37. Compilation error "Call to undefined function 'add' in function main()"

# Explanation:

A function needs to be defined or declared before it is called. In the given piece of code, function add is neither defined nor declared before it is called. Hence, the compiler will not be able to perform type-checking and therefore issues an error message.

# 38. The result of addition is 20

# Explanation:

> Backward Reference: Refer the explanation given in Answer number 3.

It is valid to declare a function within the body of some other function. The function add is declared within the body of the function main before its call. Upon invocation, function add returns the result of the addition of the values of a and b, i.e. 20. The returned result is printed by the printf function.

# 39. The result of addition is 20

# Explanation:

The only constraint about the place of declaration of a function is that it should be before its call. The declaration can be either in the local scope or in the global scope. In the given piece of code, the function add has been declared in the global scope.

> Forward Reference: Local scope and Global scope (Chapter 7).

# 40. Compilation error

# Explanation:

Shorthand declaration of the parameters in the parameter list is not allowed and this leads to the compilation error. The rectified declaration of the parameter list is as follows:

```
int add(int a, int b)
{.....}
```

# 41. Compilation error

# Explanation:

> Backward Reference: Refer the explanation given in Answer number 3.