+   - After the first character, you may use the letters a through z or A through Z, the digits 0 through 9, or underscores.

+   - The name cannot contain spaces.

When naming variables, we use the same camelCase naming convention that we introduced in Chapter 2 for control names. For example, if we are declaring a variable to hold an employee's gross pay, we might name it grossPay. Or, if we are declaring a variable to a customer number, we might name it customerNumber.

# string Variables

The first primitive data type we consider is the string data type. A variable of the string data type can hold any string of characters, such as a person's name, address, password, and so forth. Here is an example of a statement that declares a string variable named productDescription:

```
string productDescription;
```

After the variable has been declared, you can use the assignment operator (=) to store a value in the variable. Here is an example:

```
productDescription = "Italian Espresso Machine";
```

When this statement executes, the string literal "Italian Espresso Machine" is assigned to the productDescription variable. When writing an assignment statement, remember that the assignment operator assigns the value that appears on its right side to the variable that appears on its left side.

Once you have assigned a value to a variable, you can use the variable in other operations. For example, assume productLabel is the name of a Label control. The following statement assigns the productDescription string to the productLabel control's Text property:

```
productLabel.Text = productDescription;
```

After this statement executes, the string that is stored in the productDescription variable is displayed in the productLabel control. The following statement shows another example:

```
MessageBox.Show(productDescription);
```

When this statement executes, the string that is stored in the productDescription variable is displayed in a message box.

# String Concatenation

A common operation that performed on strings is concatenation, or appending one string to the end of another string. In C# you use the + operator to concatenate strings. The + operator produces a string that is the combination of the two strings used as its operands. The following code shows an example:

```
string message;
message = "Hello " + "world";
MessageBox.Show(message);
```

The first statement declares a string variable named message. The second statement combines the strings "Hello " and "world" to produce the string "Hello world". The third statement displays the contents of the message variable in a message box. When the message box is displayed, it shows the string Hello world.