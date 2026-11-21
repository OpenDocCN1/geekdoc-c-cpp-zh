
The completion list that's displayed when you enter a letter at the beginning of a line of code

![](img/71238040e6ebdb807ff663de9d2d2b61_92_0.png)

The completion list that's displayed as you enter code within a statement

![](img/71238040e6ebdb807ff663de9d2d2b61_92_1.png)

### Description

- The IntelliSense that's provided for C# 2015 lists keywords, data types, variables, objects, and classes as you type so you can enter them correctly.
- When you highlight an item in a *completion list*, a tool tip is displayed with information about the item.
- If you need to see the code behind a completion list without closing the list, press the Ctrl key. Then, the list is hidden until you release the Ctrl key.
- If you enter an opening parenthesis or brace, the closing parenthesis or brace is added automatically.

## The event handlers for the Invoice Total form

Figure 3-6 presents the two event handlers for the Invoice Total form. The code that's shaded in this example is the code that's generated when you double-click the Calculate and Exit buttons in the Form Designer. You have to enter the rest of the code yourself.

I'll describe this code briefly here so you have a general idea of how it works. If you're new to programming, however, you may not understand the code completely until after you read the next two chapters.

The event handler for the Click event of the Calculate button calculates the discount percent, discount amount, and invoice total based on the subtotal entered by the user. Then, it displays those calculations in the appropriate text box controls. For example, if the user enters a subtotal of $1000, the discount percent will be 20%, the discount amount will be $200, and the invoice total will be $800.

In contrast, the event handler for the Click event of the Exit button contains just one statement that executes the Close method of the form. As a result, when the user clicks this button, the form is closed, and the application ends.

In addition to the code that's generated when you double-click the Calculate and Exit buttons, Visual Studio generates other code that's hidden in the Designer.cs file. When the application is run, this is the code that implements the form and controls that you designed in the Form Designer. Although you may want to look at this code to see how it works, you shouldn't modify this code with the Code Editor as it may cause problems with the Form Designer. The one exception is deleting unnecessary event wiring statements.

When you enter C# code, you must be aware of the coding rules summarized in this figure. In particular, note that each method contains a block of code that's enclosed in braces. As you'll see throughout this book, braces are used frequently in C# to identify blocks of code. Also, note that each statement ends with a semicolon. This is true even if the statement spans several lines of code.

You should also realize that C# is a case-sensitive language. As a result, you must use exact capitalization for all C# keywords, class names, object names, variable names, and so on. If you use IntelliSense to help you enter your code, this shouldn't be a problem.

## The event handlers for the Invoice Total form

```csharp
private void btnCalculate_Click(object sender, EventArgs e)
{
    decimal subtotal = Convert.ToDecimal(txtSubtotal.Text);
    decimal discountPercent = 0m;
    if (subtotal >= 500)
    {
        discountPercent = .2m;
    }
    else if (subtotal >= 250 && subtotal < 500)
    {
        discountPercent = .15m;
    }
    else if (subtotal >= 100 && subtotal < 250)
    {
        discountPercent = .1m;
    }

    decimal discountAmount = subtotal * discountPercent;
    decimal invoiceTotal = subtotal - discountAmount;

    txtDiscountPercent.Text = discountPercent.ToString("p1");
    txtDiscountAmount.Text = discountAmount.ToString("c");
    txtTotal.Text = invoiceTotal.ToString("c");

    txtSubtotal.Focus();
}
```

```csharp
private void btnExit_Click(object sender, EventArgs e)
{
    this.Close();
}
```

### Coding rules

- Use spaces to separate the words in each statement.
- Use exact capitalization for all keywords, class names, object names, variable names, etc.
- End each statement with a semicolon.
- Each block of code must be enclosed in braces ({}). That includes the block of code that defines the body of a method.

### Description

- When you double-click the Calculate and Exit buttons in the Form Designer, Visual Studio generates the shaded code shown above. Then, you can enter the rest of the code within the event handlers.
- The first event handler for the Invoice Total form is executed when the user clicks the Calculate button. This method calculates and displays the discount percent, discount amount, and total based on the subtotal entered by the user.
- The second event handler for the Invoice Total form is executed when the user clicks the Exit button. This method closes the form, which ends the application.

## How to detect and correct syntax errors

As you enter code, Visual Studio checks the syntax of each statement. If a syntax error, or build error, is detected, Visual Studio displays a wavy line under the code in the Code Editor. In the Code Editor in figure 3-7, for example, you can see the lines under txtPercent and txtAmount.

If you place the mouse pointer over the code in error, a brief description of the error is displayed. In this case, the error message indicates that the name does not exist. That’s because the names entered in the Code Editor don’t match the names used by the Form Designer. If the names are correct in the Form Designer, you can easily correct these errors by editing the names in the Code Editor. In this figure, for example, the names of the text boxes should be txtDiscountPercent and txtDiscountAmount.

If the Error List window is open as shown in this figure, any errors that Visual Studio detects will also be displayed in that window. If the Error List window isn’t open, you can display it using the View➤Error List command. Then, you can jump to the error in the Code Editor by double-clicking on it in the Error List window.

When you’re first getting started with C#, you will inevitably encounter a lot of errors. As a result, you may want to keep the Error List window open all the time. This makes it easy to see errors as soon as they occur. Then, once you get the hang of working with C#, you can conserve screen space by using the Auto Hide button so this window is only displayed when you click the Error List tab at the lower edge of the screen.

If you need additional help determining the cause of a syntax error, you can use Visual Studio 2015’s new live code analysis feature. To use this feature, you can click the light bulb or link that appear when you place the mouse pointer over the error to display a list of potential fixes. Then, you can highlight a fix to preview the changes that will be made, and you can press the Enter key to apply the fix. Alternatively, you can click on a fix to apply it.

By the way, Visual Studio isn’t able to detect all syntax errors as you enter code. Instead, some syntax errors aren’t detected until the project is built. You’ll learn more about building projects later in this chapter.

The Code Editor and Error List windows with syntax errors displayed

![](img/71238040e6ebdb807ff663de9d2d2b61_96_0.png)

Error List window

### Description

- Visual Studio checks the syntax of your C# code as you enter it. If a *syntax error* (or *build error*) is detected, it’s highlighted with a wavy underline in the Code Editor, and you can place the mouse pointer over it to display a description of the error.
- If the Error List window is open, all of the build errors are listed in that window. Then, you can double-click on any error in the list to take you to its location in the Code Editor. When you correct the error, it’s removed from the error list.
- If the Error List window isn’t open, you can display it by selecting the Error List command from the View menu. Then, if you want to hide this window, you can click its Auto Hide button.
- To display a list of potential fixes for an error, you can click the Show Potential Fixes link that’s displayed below the description of the error when you point to the error. You can also display this list by clicking the light bulb that appears below the error when you point to it or in the margin to the left of the error when you click in it. This is part of a new feature of Visual Studio 2015 called *live code analysis*.
- You can highlight a potential fix in the list to preview the changes, and you can apply a fix by clicking on it or highlighting it and pressing Enter.
- Visual Studio doesn’t detect some syntax errors until the project is built. As a result, you may encounter more syntax errors when you build and run the project.

Figure 3-7 How to detect and correct syntax errors
