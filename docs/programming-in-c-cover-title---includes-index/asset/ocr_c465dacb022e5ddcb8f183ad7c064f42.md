39. 1 2 3

**Explanation:**
The compiler uses the initializers in the initialization list to determine the size of the array and to initialize the array locations.

40. Compilation error (Too many initializers)

**Explanation:**
The number of initializers in the initialization list cannot be more than the value of the size specifier. They can be less than or at most equal to the value of the size specifier.

41. 1 2 3 4 0 0

**Explanation:**
If the number of initializers in the initialization list is less than the value of the size specifier, the leading array locations equal to the number of initializers get initialized with the values of initializers. The rest of the array locations get initialized to 0 (if it is an integer array), 0.0 (in case of float array) and '\0', i.e. null character (if array is of character type).

42. 2 3 Garbage Value

**Explanation:**
In C language, an array index starts from 0 and the maximum value of the valid index is size-1. However, if the index value greater than the maximum valid value is used, there will be no compilation error as C language does not provide an array index out-of-bound check. If array is accessed with an out-of-bound index, the result will be a garbage value. In the extreme case, the program may terminate.

43. 1 2 10

**Explanation:**
To access an array location, an expression of array type and an expression of integral type are used with a subscript operator. In the statement arr[0][2]=0; arr is an expression of array type and 0,1,2 is an expression of integer type. The expression 0,1,2 evaluates to 2 as the result of the evaluation of a comma operator is the result of evaluation of the right-most sub-expression. Hence, 0 is assigned to arr[2].

44. 1 2 3 10 5

**Explanation:**

↩ **Backward Reference:** Refer to the explanation given in Answer number 43.

45. Compilation error (Illegal use of floating point)

**Explanation:**
An expression of float type cannot be used with a subscript operator. Hence, writing d[2.5+1.5] is not valid and leads to a compilation error.

46. The number of elements in array are 4

**Explanation:**
When the sized operator is applied on the operand of an array type, the result is the total number of bytes allocated to the array. So, sizeof(array) results in 8. However, sizeof(array[0]) gives the size of one element of the array, i.e. 2. Hence, sizeof(array)/sizeof(array[0]) results in 4.