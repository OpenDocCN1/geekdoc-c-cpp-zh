The Click event handler for the OK button begins in line 26. Let's take a closer look at the event handler's code:

+   - Line 28 declares a `string` variable named `selection`. This variable will hold the item that is selected from the ListBox control.
+   - Lines 31–35 declare a `string` array named `colonies`. The array is initialized with the names of the U.S. colonies.
+   - The `If` statement that begins in line 37 determines whether an item has been selected in the `selectionListBox` control. If an item has been selected, the following actions take place:
+   - Line 40 gets the selected item and assigns it to the `selection` variable.
+   - The `if` statement in line 43 calls the `SequentialSearch` method, passing the `colonies` array and the `selection` variable as arguments. If the value of the `selection` variable is found in the `colonies` array, the method returns a value other than -1, and line 45 displays a message box informing the user that the selected item was one of the colonies. However, if the value of the `selection` variable is not found in the `colonies` array, the method will return -1, and line 49 displays a message box informing the user that the selected item was not one of the colonies.

# Copying an Array

Because an array is an object, there is a distinction between an array and the variable that references it. The array and the reference variable are two separate entities. This is important to remember when you wish to copy the contents of one array to another. You might be tempted to write something like the following code, thinking that you are copying an array:

```
int[] array1 = { 2, 4, 6, 8, 10 };
int[] array2 = array1; // This does not copy array1.
```

The first statement creates an array referenced by the `array1` variable. The second statement assigns `array1` to `array2`. This does not make a copy of the array referenced by `array1`. Rather, it assigns the reference that is in `array1` to `array2`. After this statement executes, both `array1` and `array2` variables will reference the same array. This type of assignment operation is called a **reference copy**. Only a reference to the array object is copied, not the contents of the array object. This is illustrated in Figure 7-23.

# Figure 7-23 Both `array1` and `array2` referencing the same array

![](bbox=[0.3, 0.68, 0.7, 0.79])

If you want to make a copy of an array, you must create the second array in memory and then copy the individual elements of the first array to the second. This is usually best done with a loop, such as the following:

```
1 const int SIZE = 5;
2 int[] firstArray = { 5, 10, 15, 20, 25 };
3 int[] secondArray = new int[SIZE];
4
```