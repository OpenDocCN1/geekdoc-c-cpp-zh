+   2. This statement, which is also in the `firstButton_Click` event handler, assigns the `nameTextBox` control's Text property to the `myName` variable.

+   3. This statement, which is in the `secondButton_Click` event handler, attempts to assign the `myName` variable to the `outputLabel` control's Text property. This statement will not work, however, because the `myName` variable is local to the `firstButton_Click` event handler, and statements in the `secondButton_Click` event handler cannot access it.

# ## Scope of a Variable

Programmers use the term scope to describe the part of a program in which a variable may be accessed. A variable is visible only to statements inside the variable's scope.

A local variable's scope begins at the variable's declaration and ends at the end of the method in which the variable is declared. As you saw in the previous example, a local variable cannot be accessed by statements that are outside the method. In addition, a local variable cannot be accessed by code that is inside the method but before the variable's declaration.

# ## Lifetime of a Variable

A variable's lifetime is the time period during which the variable exists in memory while the program is executing. A local variable is created in memory when the method in which it is declared starts executing. When the method ends, all the method's local variables are destroyed. So, a local variable's lifetime is the time during which the method in which it is declared is executing.

# ## Duplicate Variable Names

You cannot declare two variables with the same name in the same scope. For example, if you declare a variable named `productDescription` in an event handler, you cannot declare another variable with that name in the same event handler. You can, however, have variables of the same name declared in different methods.

# ## Assignment Compatibility

You can assign a value to a variable only if the value is compatible with the variable's data type. Only strings are compatible with the `string` data type, so all the assignments in the following code sample work:

```
1 // Declare and initialize a string variable.
2 string productDescription = "Chocolate Truffle";
3
4 // Declare another string variable.
5 string myFavoriteProduct;
6
7 // Assign a value to a string variable.
8 myFavoriteProduct = productDescription;
9
10 // Assign a value from a TextBox to a string variable.
11 productDescription = userInputTextBox.Text;
```

The following comments explain these lines of code:

+   * In line 2 we initialize a `string` variable with a string literal. This works because string literals are assignment compatible with `string` variables.