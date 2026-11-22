Because the size declarator is omitted, C++ counts the number of items in the initialization list and gives the array that many elements.

> NOTE: You must provide an initialization list if you leave out an array's size declarator. Otherwise, C++ doesn't know how large to make the array.

# The Range-Based for Loop

CONCEPT: The range-based for loop is a loop that iterates once for each element in an array. Each time the loop iterates, it copies an element from the array to a variable. The range-based for loop was introduced in C++ 11.

C++ 11 provides a specialized version of the for loop that, in many circumstances, simplifies array processing. It is known as the range-based for loop. When you use the range-based for loop with an array, the loop automatically iterates once for each element in the array. For example, if you use the range-based for loop with an eight-element array, the loop will iterate eight times. Because the range-based for loop automatically knows the number of elements in an array, you do not have to use a counter variable to control its iterations, as with a regular for loop. Additionally, you do not have to worry about stepping outside the bounds of an array when you use the range-based for loop.

The range-based for loop is designed to work with a built-in variable known as the range variable. Each time the range-based for loop iterates, it copies an array element to the range variable. For example, the first time the loop iterates, the range variable will contain the value of element 0, the second time the loop iterates, the range variable will contain the value of element 1, and so forth.

Here is the general format of the range-based for loop:

```
for (dataType rangeVariable : array) statement;
```

Let's look at the syntax more closely as follows:

+   - dataType is the data type of the range variable. It must be the same as the data type of the array elements, or a type that the elements can automatically be converted to.
+   - rangeVariable is the name of the range variable. This variable will receive the value of a different array element during each loop iteration. During the first loop iteration, it receives the value of the first element; during the second iteration, it receives the value of the second element, and so forth.
+   - array is the name of an array on which you wish the loop to operate. The loop will iterate once for every element in the array.
+   - statement is a statement that executes during a loop iteration. If you need to execute more than one statement in the loop, enclose the statements in a set of braces.

For example, assume that you have the following array definition:

```
int numbers[] = { 3, 6, 9 };
```