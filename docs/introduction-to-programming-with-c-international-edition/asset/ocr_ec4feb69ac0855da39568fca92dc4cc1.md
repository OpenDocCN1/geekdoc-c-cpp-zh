push the newly scanned operator to the stack (line 102). If a token is a ( symbol (line 104), push it to operatorStack. If a token is a ) symbol (line 108), process all the operators from the top of operatorStack until seeing the ) symbol (lines 111–114) and pop the ) symbol from the stack (line 116).

After all tokens are considered, the program processes the remaining operators in operatorStack (lines 125–128).

The processAnOperator function (lines 136–150) processes an operator. The function pops the operator from operatorStack (line 139) and pops two operands from operandStack (lines 140–141). Depending on the operator, the function performs an operation and pushes the result of the operation back to operandStack (lines 143, 145, 147, 149).

+   12.18 Trace how the expression (3 + 4) * (1 – 3) – ((1 + 3) * 5 – 4) is evaluated using the program in Listing 12.11.

# Key Terms

| template | 476 | template prefix | 478 |
|---|---|---|---|
| template class | 482 | type parameter | 478 |
| template function | 487 | | |

# Chapter Summary

+   1. Templates provide the capability to parameterize types in functions and classes.
+   
+   2. You can define functions or classes with generic types that can be substituted for concrete types by the compiler.
+   
+   3. The definition for the function template begins with the keyword template followed by a list of parameters. Each parameter must be preceded by the interchangeable keywords class or typename in the form
+   <typename typeParameter> or
+   <class typeParameter>
+   
+   4. When you define a generic function, it is better to start with a nongeneric function, debug and test it, and then convert it to a generic function.
+   
+   5. The syntax for class templates is basically the same as that for function templates. You place the template prefix before the class definition, just as you place the template prefix before the function template.
+   
+   6. If the elements need to be processed in a last-in first-out fashion, use a stack to store the elements.
+   
+   7. The array size is fixed after it is created. C++ provides the vector class, which is more flexible than arrays.
+   
+   8. The vector class is a generic class. You can use it to create objects for concrete types.
+   
+   9. You can use a vector object just like an array, but a vector’s size can grow automatically if needed.