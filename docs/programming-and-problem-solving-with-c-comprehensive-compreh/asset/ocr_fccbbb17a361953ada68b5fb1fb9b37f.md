You are much more likely to spot an error (or to avoid making an error in the first place) if you write something like: for (level = 0; level < NUM_LEVELS; level++) than if you use a literal constant as the upper limit for the index variable.

# Testing and Debugging Hints

+   1. When an individual component of a one-dimensional array is accessed, the index must be within the range 0 through the array size minus 1. Attempting to use an index value outside this range will cause the program to access memory locations outside the array.

+   2. The individual components of an array are themselves variables of the component type. When values are stored into an array, they should either be of the component type or be explicitly converted to the component type; otherwise, implicit type coercion occurs.

+   3. C++ does not allow aggregate operations on arrays; that is, it does not support aggregate assignment, aggregate comparison, aggregate I/O, or aggregate arithmetic. You must write code to do all of these operations, one array element at a time.

+   4. Omitting the size of a one-dimensional array in its declaration is permitted only in two cases: (1) when an array is declared as a parameter in a function heading and (2) when an array is initialized in its declaration. In all other declarations, you must specify the size of the array with a constant integer expression.

+   5. If an array parameter is incoming only, declare the parameter as const to prevent the function from accidentally modifying the caller’s argument.

+   6. Don’t pass an individual array component as an argument when the function expects to receive the base address of an entire array.

+   7. The size of an array is fixed at compile time, but the number of values actually stored there is determined at run time. Therefore, an array must be declared to be as large as it could ever be for the particular problem. Subarray processing is used to process only those components that contain data.

+   8. When functions perform subarray processing on a one-dimensional array, you must pass both the array and the number of items actually used or