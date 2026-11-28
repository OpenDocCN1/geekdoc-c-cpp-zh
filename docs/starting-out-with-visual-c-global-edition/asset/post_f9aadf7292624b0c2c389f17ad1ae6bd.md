
- After the first character, you may use the letters a through z or A through Z, the digits 0 through 9, or underscores.
- The name cannot contain spaces.

When naming variables, we use the same camelCase naming convention that we introduced in Chapter 2 for control names. For example, if we are declaring a variable to hold an employee's gross pay, we might name it grossPay. Or, if we are declaring a variable to a customer number, we might name it customerNumber.

## string Variables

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

## String Concatenation

A common operation that performed on strings is concatenation, or appending one string to the end of another string. In C# you use the + operator to concatenate strings. The + operator produces a string that is the combination of the two strings used as its operands. The following code shows an example:

```
string message;
message = "Hello " + "world";
MessageBox.Show(message);
```

The first statement declares a string variable named message. The second statement combines the strings "Hello " and "world" to produce the string "Hello world". The third statement displays the contents of the message variable in a message box. When the message box is displayed, it shows the string Hello world.

Let's look at an application that further demonstrates string concatenation. In the Chap03 folder of this book's student sample programs (available for download at www.pearsonglobaleditions.com/Gaddis), you will find a project named String Variable Demo. Figure 3-5 shows the form, with most of the control properties specified, and Figure 3-6 shows the form's code. (In Figure 3-6, to conserve space on the page, we have scrolled past the using directives that appear at the top of the code file.)

## Figure 3-5 The String Variable Demo application

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_142_0.png)

## Figure 3-6 The form's code (excluding the using directives)

```
namespace String_Variable_Demo
{
    public partial class Form1 : Form
    {
        public Form1()
        {
            InitializeComponent();
        }

        private void showNameButton_Click(object sender, EventArgs e)
        {
            // Declare a string variable to hold the full name.
            string fullName;

            // Combine the names, with a space between them. Assign the
            // result to the fullName variable.
            fullName = firstNameTextBox.Text + " " + lastNameTextBox.Text;

            // Display the fullName variable in the fullNameLabel control.
            fullNameLabel.Text = fullName;
        }

        private void exitButton_Click(object sender, EventArgs e)
        {
            // Close the form.
            this.Close();
        }
    }
}
```

In Figure 3-6, three statements in the showNameButton_Click event handler are pointed out:

- This statement is a variable declaration. It declares a string variable named fullName.
- This statement assigns the result of a string concatenation to the fullName variable. The string that is assigned to the variable begins with the value of the firstNameTextBox control's Text property, followed by a space (" "), followed by the value of the lastNameTextBox control's Text property. For example, if the user has entered Joe into the firstNameTextBox control and Smith into the lastNameTextBox control, this statement will assign the string "Joe Smith" to the fullName variable.
- This statement assigns the fullName variable to the fullNameLabel control's Text property. As a result, the string that is stored in the fullName variable is displayed in the fullNameLabel control.

If you run the application, Figure 3-7 shows an example of how the form appears after you have entered Chris for the first name and Jones for the last name and clicked the showNameButton control.

## Figure 3-7 The user's full name displayed in the label

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_143_0.png)

## Declaring Variables before Using Them

The purpose of a variable declaration statement is to tell the compiler that you plan to use a variable of a specified name to store a particular type of data in the program. A variable declaration statement causes the variable to be created in memory. For this reason, a variable's declaration statement must appear before any other statements in the method that use the variable. This makes perfect sense because you cannot store a value in a variable if the variable has not been created in memory.

## Local Variables

Notice that the fullName variable in Figure 3-6 is declared inside the event handler method. Variables that are declared inside a method are known as local variables. A local variable belongs to the method in which it is declared, and only statements inside that method can access the variable. (The term *local* is meant to indicate that the variable can be used only locally, within the method in which it is declared.)

An error will occur if a statement in one method tries to access a local variable that belongs to another method. For example, let's go over the sample code shown in Figure 3-8:

- This statement declares a string variable named myName. The variable is declared inside the firstButton_Click event handler, so it is local to that method.

## Figure 3-8 One method trying to access a variable that is local to another method

```
private void firstButton_Click(object sender, EventArgs e)
{
    // Declare a string variable.
    string myName;
    // Assign the nameTextBox control's Text property
    // to the myName variable.
    myName = nameTextBox.Text;
}
private void secondButton_Click(object sender, EventArgs e)
{
    // Assign the myName variable to the outputLabel
    // control's Text property.
    outputLabel.Text = myName;  <-- ERROR!
}
```

- This statement, which is also in the `firstButton_Click` event handler, assigns the `nameTextBox` control's Text property to the `myName` variable.
- This statement, which is in the `secondButton_Click` event handler, attempts to assign the `myName` variable to the `outputLabel` control's Text property. This statement will not work, however, because the `myName` variable is local to the `firstButton_Click` event handler, and statements in the `secondButton_Click` event handler cannot access it.

## Scope of a Variable

Programmers use the term scope to describe the part of a program in which a variable may be accessed. A variable is visible only to statements inside the variable's scope.

A local variable's scope begins at the variable's declaration and ends at the end of the method in which the variable is declared. As you saw in the previous example, a local variable cannot be accessed by statements that are outside the method. In addition, a local variable cannot be accessed by code that is inside the method but before the variable's declaration.

## Lifetime of a Variable

A variable's lifetime is the time period during which the variable exists in memory while the program is executing. A local variable is created in memory when the method in which it is declared starts executing. When the method ends, all the method's local variables are destroyed. So, a local variable's lifetime is the time during which the method in which it is declared is executing.

## Duplicate Variable Names

You cannot declare two variables with the same name in the same scope. For example, if you declare a variable named `productDescription` in an event handler, you cannot declare another variable with that name in the same event handler. You can, however, have variables of the same name declared in different methods.

## Assignment Compatibility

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

- In line 2 we initialize a `string` variable with a string literal. This works because string literals are assignment compatible with `string` variables.
