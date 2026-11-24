To set valuesPtr to point to the second element of the values array, you apply the address operator to values[1] and assign the result to valuesPtr:
valuesPtr = &values[1];

If valuesPtr points to values[0], you can set it to point to values[1] by simply adding 1 to the value of valuesPtr:
valuesPtr += 1;

This is a perfectly valid expression in Objective-C and can be used for pointers to any data type.

In general, if a is an array of elements of type x, px is of type “pointer to x,” and i and n are integer constants of variables, the statement
px = a;

sets px to point to the first element of a, and the expression
*(px + i)

subsequently references the value contained in a[i]. Furthermore, the statement
px += n;

sets px to point to n elements further in the array, no matter what type of element the array contains.

Suppose that fractionsPtr points to a fraction stored inside an array of fractions. Further suppose that you want to add it to the fraction contained in the next element of the array and assign the result to the fraction object result. You could do this by writing the following:
result = *fractionsPtr add: *(fractionsPtr + 1));

The increment and decrement operators (++ and --) are particularly handy when dealing with pointers. Applying the increment operator to a pointer has the same effect as adding 1 to the pointer, whereas applying the decrement operator has the same effect as subtracting 1 from the pointer (here “1” means one unit, or the size of the data item the pointer is declared to point to). So if textPtr were defined as a char pointer and were set to point to the beginning of an array of chars called text, the statement
++textPtr;

would set textPtr to point to the next character in text, which is text[1]. In a similar fashion, the statement
--textPtr;

would set textPtr to point to the previous character in text (assuming, of course, that textPtr was not pointing to the beginning of text before this statement executed).

Comparing two pointer variables in Objective-C is perfectly valid. This is particularly useful when comparing two pointers in the same array. For example, you could test the pointer valuesPtr to see whether it points past the end of an array containing 100 elements by comparing it a pointer to the last element in the array. So the expression
valuesPtr > &values[99]