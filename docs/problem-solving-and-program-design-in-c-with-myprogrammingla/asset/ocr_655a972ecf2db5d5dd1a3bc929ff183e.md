# 10.7 Common Programming Errors

When programmers manipulate structure types, their most common error is incorrect use of a component selected for processing. When using the direct selection operator (.), always be aware of the type of the component selected, and use the value in a manner consistent with its type. For example, if the component selected is an array, passing it to a function as an output argument does not require application of the address-of operator.

If a structure output parameter is used in a function, one can avoid the operator precedence problems associated with combining the indirection (*) and direct component selection (.) operators by using the indirect component selection operator (->).

C allows the use of structure type values in assignment statements as function arguments and as function results, so one can easily forget that expressions of these types cannot be operands of equality comparators or arguments of printf and scanf. You can select simple components from a structure to use in these contexts, or you can write your own type-specific equality and I/O functions.

When you use a union type, referencing a component that is not currently valid is easy to do. It is helpful to place the union within another structure that contains a component whose value indicates which interpretation of the union is correct. Then all manipulation of the union can fall within if or switch statements that reference the union component based on the value of the associated structure component.

# Chapter Review

+   1. C permits the user to define a type composed of multiple named components.

+   2. A component of a structure is referenced by placing the direct component selection operator (.) between the structure variable name and the component name.

+   3. A component of a structured output parameter is referenced by placing the indirect component selection operator (->) between the structure variable name and the component name.

+   4. User-defined structure types can be used in most situations where built-in types are valid. Structured values can be function arguments and function results and can be copied using the assignment operator; structure types are legitimate in declarations of variables, of structure components, and of arrays.

+   5. Structured values cannot be compared for equality using the == and != operators.