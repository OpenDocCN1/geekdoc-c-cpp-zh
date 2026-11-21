+   1. Return to the Methods project. (This project is already open in Visual Studio 2022 if you’re continuing from the previous exercise. If you are not, open it from the **Microsoft Press\\VCSBS\\ Chapter 3\\Methods** folder in your **Documents** folder.)

+   2. Display the code for MainPage.xaml.cs in the Code and Text Editor window.

+   3. Locate the calculateClick method in the Code and Text Editor window. Look at the first two statements of this method after the try statement and opening brace. (You’ll learn about try statements in Chapter 6, “Managing errors and exceptions.”)

These statements look like this:

```
int leftHandSide = System.Int32.Parse(lhsOperand.Text);
int rightHandSide = System.Int32.Parse(rhsOperand.Text);
```

These two statements declare two int variables: leftHandSide and rightHandSide. Notice how the variables are initialized. In both cases, the Parse method of the System.Int32 struct is called. (System is a namespace, and Int32 is the name of the struct in this namespace. You’ll learn about structs in Chapter 9, “Creating value types with enumerations and structures.”) You have seen this method before; it takes a single string parameter and converts it to an int value. These two lines of code take what the user has typed into the lhsOperand and rhsOperand boxes on the form and convert it to int types.

+   4. Look at the fourth statement in the calculateClick method (after the if statement and another opening brace):

```
calculatedValue = addValues(leftHandSide, rightHandSide);
```

This statement calls the addValues method, passing the values of the leftHandSide and rightHandSide variables as its arguments. The value returned by the addValues method is stored in the calculatedValue variable.

+   5. Look at the next statement:

```
showResult(calculatedValue);
```

This statement calls the showResult method passing the value in the calculatedValue variable as its argument. The showResult method does not return a value.

+   6. In the Code and Text Editor window, find the showResult method you looked at earlier.

The only statement of this method is this:

```
result.Text = answer.ToString();
```

Notice that the ToString method call uses parentheses even though there are no arguments.