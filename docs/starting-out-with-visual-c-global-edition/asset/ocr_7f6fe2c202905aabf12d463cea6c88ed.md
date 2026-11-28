# ## 6.3 Passing Arguments to Methods

**CONCEPT:** An argument is any piece of data that is passed into a method when the method is called. A parameter is a variable that receives an argument that is passed into a method.

Sometimes it is useful not only to call a method, but also to send one or more pieces of data into the method. Pieces of data that are sent into a method are known as arguments. The method can use its arguments in calculations or other operations.

You are already familiar with how to use arguments in a method call. For example, look at the following statement:

```
```
MessageBox.Show("Hello");
```
```

This statement calls the `MessageBox.Show` method and passes the string `"Hello"` as an argument. Here is another example:

```
```
number = int.Parse(str);
```
```

Assume that `number` is an `int` variable and `str` is a string variable. This statement calls the `int.Parse` method, passing the `str` variable as an argument.

If you are writing a method and you want it to receive arguments when it is called, you must equip the method with one or more parameter variables. A **parameter variable**, often simply called a **parameter**, is a special variable that receives an argument when a method is called. Here is an example of a method that has a parameter variable:

```
```
private void DisplayValue(int value)
{
    MessageBox.Show(value.ToString());
}
```
```

Notice the `int` variable declaration that appears inside the parentheses `(int value)`. This is the declaration of a parameter variable, which enables the `DisplayValue` method to accept an `int` value as an argument. Here is an example of a call to the `DisplayValue` method, passing 5 as an argument:

```
```
DisplayValue(5);
```
```

This statement executes the `DisplayValue` method. The argument that is listed inside the parentheses is assigned to the method's parameter variable, `value`. This is illustrated in Figure 6-10.

# ### Figure 6-10 Passing the value 5 to the `DisplayValue` method

![](bbox=[0.245, 0.755, 0.755, 0.885])

Inside the `DisplayValue` method, the variable `value` will contain the value of whatever argument was passed into it. If we pass 5 as the argument, the method will display the value 5 in a message box.