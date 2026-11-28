The statements that appear inside the curly braces are the body of the loop. These are the statements executed each time the loop iterates. As with other control structures, the curly braces are optional if the body of the loop contains only one statement, as shown in the following general format:

```
foreach(Type VariableName in ArrayName)
statement;
```

Let's take a closer look at the items appearing inside the parentheses:

+   - Type is the data type of the values in the array.
+   - VariableName is the name of the iteration variable.
+   - in is a keyword that must appear after VariableName.
+   - ArrayName is the name of an array.

Suppose we have the following array declaration:

```
int[] numbers = ( 3, 6, 9 );
```

We can use the following foreach loop to display the contents of the numbers array:

```
foreach (int val in numbers)
{
    MessageBox.Show(val.ToString());
}
```

Because the numbers array has three elements, this loop will iterate three times. The first time it iterates, val will contain the value of numbers[0], so a message box will display the value 3. During the second iteration, val will contain the value of numbers[1], so a message box will display the value 6. During the third iteration, val will contain the value of numbers[2], so a message box will display the value 9.

# The foreach Loop versus the For Loop

When you need to read the values that are stored in an array from the first element to the last element, the foreach loop is simpler to use than the for loop. With the foreach loop, you do not have to be concerned about the size of the array, and you do not have to create a counter variable to hold subscripts; however, because the iteration variable is read only, there are circumstances in which the foreach loop is not adequate. You cannot use the foreach loop if you need to do any of the following:

+   - Change the contents of an array element
+   - Work through the array elements in reverse order
+   - Access some, but not all, of the array elements
+   - Simultaneously work with two or more arrays within the loop

In any of these circumstances, you should use the for loop to process the array.

# Reassigning an Array Reference Variable

It is possible to reassign an array reference variable to a different array, as demonstrated by the following code sample:

```
1 // Create an array referenced by the numbers variable.
2 int[] numbers = new int[6];
3
4 // Reassign the numbers variable to a new array.
5 numbers = new int[3];
```

The statement in line 2 creates a six-element int array. A reference to the array is assigned to the numbers variable. Figure 7-11 shows how the numbers variable references the six-element array after this statement executes.