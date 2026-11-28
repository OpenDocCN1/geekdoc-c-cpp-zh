# Figure 7-14 The File To Array form

![](bbox=[0.451, 0.113, 0.691, 0.258])

# 7.4 Passing Arrays as Arguments to Methods

**CONCEPT:** An array can be passed as an argument to a method. To pass an array, you pass the variable that references the array.

Sometimes you will want to write a method that accepts an entire array as an argument and performs an operation on the array. For example, the following code shows a method named ShowArray. The method accepts an array of strings as an argument and displays each element in a message box.

```
1 private void ShowArray(string[] strArray)
2 {
3    foreach (string str in strArray)
4    {
5       MessageBox.Show(str);
6    }
7 }
```

Notice in line 1 that the method has a parameter variable named strArray and that the parameter's data type is string[]. The expression string[] indicates that this parameter variable is a reference to a string array. When you call this method, you must pass a string array as an argument.

When you call a method and pass an array as an argument, you simply pass the variable that references the array. The following code shows an example of how the ShowArray method (previously shown) might be called:

```
1 // Create an array of strings.
2 string[] people = { "Bill", "Jill", "Phil", "Will" };
3
4 // Pass the array to the ShowArray method.
5 ShowArray(people);
```

Line 2 creates an array of strings named people and initializes it with four strings. Line 5 calls the ShowArray method passing the people array as an argument.

Keep in mind that arrays are always passed by reference. When you pass an array as an argument, the thing that is passed into the parameter variable is a reference to the array. This is illustrated in Figure 7-15. As shown in the figure, the people variable contains a reference to an array. When the people variable is passed to the ShowArray method, the reference to the array is passed into the strArray parameter variable. Figure 7-16 shows that while the ShowArray method is executing, the people variable and the strArray parameter variable reference the same array in memory.