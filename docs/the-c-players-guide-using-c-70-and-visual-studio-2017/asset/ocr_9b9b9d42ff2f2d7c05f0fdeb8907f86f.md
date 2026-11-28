```
if(numbers != null) 
  numbers[3] = 6;
```

Value types cannot be assigned a value of **null**.

Checking for null is incredibly common. While the approach above covers you in all cases, C# 6 introduced a new pair of operators that allow you to check for null using much more concise syntax. For more information on this other syntax, see the section called *Simple Null Checks: Null Propagation Operators* in Chapter 43.

# ## Value and Reference Semantics

If the only difference between value and reference types was whether they stored their data “on site” or off elsewhere in the heap, I wouldn’t normally worry about that kind of detail for an introductory book like this. However, there’s more to it. Because of this difference, we get different behavior.

Reference types have what’s called *reference semantics*, and value types have *value semantics* or *copy semantics*. Let’s compare these two with an example, using the **int** type (a value type) and an array of ints (the array is a reference type, even though it contains things that are value types). Let’s say you have the following code:

```
int a = 3;
int b = a;
b++;
```

We’ve created two variables with the **int** type. We place the value 3 inside **a**. We then assign the contents of **a** to **b**. Doing this means reading the contents of **a** (which is 3) and putting that value into **b**. Next, we modify **b** by incrementing it so **b** is now 4. But **a** is still the original value of 3. When we assign the contents of **a** to **b**, we made a new copy for **b**. Whatever happens with the **b** variable won’t affect the original **a** variable.

Interestingly, the exact same thing happens with reference types, but because the variable contains only a reference instead of the actual value, we get different behavior entirely. Take a look at this example:

```
int[] a = new int[]{ 1, 2, 3 };
int[] b = a;
b[0] = 17;
Console.WriteLine(a[0]); // This will print out 17.
```

When we create our array, the entire contents of the array are placed in the heap. While **a** may be stored on the stack, it will contain a reference to the array out in the heap. When we assign the value of **a** to the variable **b**, we read the value from **a**, which is a reference, and copy it into **b**. But copying a reference gives **b** a reference to the same object on the heap. At this point, both of our variables are referencing the same array in the heap. We then modify that array by going through the **b** variable, but since the two things reference the same memory location in the heap, **a** has been modified as well.

![](bbox=[0.54, 0.7, 0.87, 0.82])

This same thing happens as you send things to methods as parameters. For value types, the value is copied over to the parameter. Inside the method, we have a copy of the data. Changing the variable there won’t affect the original, back in the calling method.

For reference types, while you’re still technically passing a copy of the variable’s contents, it is a copy of a reference, so inside of the method, the parameter is referencing the exact same thing on the heap. Making changes to it inside of the method affects the thing back in the calling method.