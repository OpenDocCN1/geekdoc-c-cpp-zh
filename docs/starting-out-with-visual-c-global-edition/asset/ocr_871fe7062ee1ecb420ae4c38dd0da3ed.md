# Figure 7-20 After line 29 executes in the Change Array 2 application

```
private void goButton_Click(object sender, EventArgs e)
{
    // Create an int array.
    int[] numbers = { 1, 2, 3 };
    and so forth...
    ChangeArray(ref numbers);
    and so forth...
}
private void ChangeArray(ref int[] iArray)
{
    const int NEW_SIZE = 5;
    // Make iArray reference a different array.
    iArray = new int[NEW_SIZE];
    // Set the new array's elements to 99.
    for (int index = 0; index < iArray.Length; index++)
        iArray[index] = 99;
}
```

Figure 7-21 shows the application's form just after the user has clicked the Go button. Notice from the program's output that after the ChangeArray method has been called, the numbers variable references a five-element array, and each element's value is 99.

# Figure 7-21 The Change Array 1 application

![](bbox=[0.42, 0.56, 0.72, 0.73])

# Checkpoint

+   7.11 When you pass an array as an argument, what is passed into the parameter variable?

+   7.12 Does a method that receives an array as an argument have access to the actual array or only a copy of the array?

+   7.13 What is the result when you use either the ref or out keyword with an array parameter?