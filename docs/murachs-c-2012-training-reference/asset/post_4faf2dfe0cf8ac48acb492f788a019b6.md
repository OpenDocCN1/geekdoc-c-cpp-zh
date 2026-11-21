
## A method with comments

```csharp
private void btnCalculate_Click(object sender, System.EventArgs e)
{
    /********************************************************************
    * This method calculates the total
    * for an invoice depending on a
    * discount that's based on the subtotal
    ********************************************************************/

    // get the subtotal amount from the Subtotal text box
    decimal subtotal = Convert.ToDecimal(txtSubtotal.Text);

    // set the discountPercent variable based
    // on the value of the subtotal variable
    decimal discountPercent = 0m; // the m indicates a decimal value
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

    // calculate and assign the values for the
    // discountAmount and invoiceTotal variables
    decimal discountAmount = subtotal * discountPercent;
    decimal invoiceTotal = subtotal - discountAmount;

    // format the values and display them in their text boxes
    txtDiscountPercent.Text = discountPercent.ToString("p1"); // percent format
    txtDiscountAmount.Text = discountAmount.ToString("c"); // currency format
    txtTotal.Text = invoiceTotal.ToString("c");

    // move the focus to the Subtotal text box
    txtSubtotal.Focus();
}
```

## Description

- Comments are used to help document what a program does and what the code within it does.
- To code a single-line comment, type // before the comment. You can use this technique to add a comment on its own line or to add a comment at the end of a line.
- To code a delimited comment, type /* at the start of the comment and */ at the end. You can also code asterisks to identify the lines in the comment, but that isn't necessary.

## How to work with the Text Editor toolbar

Figure 3-10 shows how you can use the Text Editor toolbar to work with code. If you experiment with this toolbar, you'll find that its buttons provide some useful functions for working with comments and for moving from one place to another.

In particular, you can use the Text Editor toolbar to comment out several lines of code during testing by selecting the lines of code and then clicking on the Comment button. Then, you can test the program without those lines of code. If necessary, you can use the Uncomment button to restore those lines of code.

You can also use the Text Editor toolbar to work with bookmarks. After you use the Toggle Bookmark button to mark lines of code, you can easily move between the marked lines of code by using the Next and Previous buttons. Although you usually don't need bookmarks when you're working with simple applications like the one shown here, bookmarks can be helpful when you're working with applications that contain more than a few pages of code.

## How to collapse or expand blocks of code

As you write the code for an application, you may want to collapse or expand some of the regions, comments, and methods to make it easier to scroll through the code and locate specific sections of code. To do that, you can use the techniques described in figure 3-10. In this figure, for example, the frmInvoiceTotal method has been collapsed so all you can see is its method declaration.

You may also want to collapse or expand code before you print it. Then, in the dialog box for the File->Print command, you can check or uncheck the Hide Collapsed Regions box. If this box is checked, Visual Studio will only print the code that's displayed in the Code Editor.

## The Code Editor and the Text Editor toolbar

![](img/02fb839fef7d0d6dbcc9389ed7c298da_96_0.png)

## How to use the buttons of the Text Editor toolbar

- To display or hide the Text Editor toolbar, right-click in the toolbar area and choose Text Editor from the shortcut menu.
- To comment or uncomment several lines of code, select the lines and click the Comment or Uncomment button. During testing, you can comment out coding lines so they won’t be executed. That way, you can test new statements without deleting the old statements.
- To move quickly between lines of code, you can use the last four buttons on the Text Editor toolbar to set and move between bookmarks.

## How to collapse or expand regions of code

- If a region of code appears in the Code Editor with a minus sign (-) next to it, you can click the minus sign to collapse the region so just the first line is displayed.
- If a region of code appears in the Code Editor with a plus sign (+) next to it, you can click the plus sign to expand the region so all of it is displayed.

## How to zoom in and out

Visual Studio 2012 also provides the ability to zoom in and out of the code in the Code Editor. You may want to zoom into the code if it’s difficult to read. In contrast, you may want to zoom out of the code if you want to be able to see more of it at one time.

Figure 3-11 illustrates how the zoom feature works. Here, the Code Editor is zoomed in to 121% as indicated in the lower left corner of the window.

## How to highlight symbols

Figure 3-11 also illustrates Visual Studio’s ability to highlight symbols in the Code Editor. Here, you can see that I clicked on the variable named discountPercent in the declaration for that variable. When I did that, all the occurrences of that variable in the code for the form were highlighted. This can help you easily see where and how a symbol is used. In addition to variable names, you can highlight the names of classes, objects, properties, and methods.

## How to print the source code

Sometimes, it helps to print the code for the class that you’re working on in the Code Editor window. To do that, you use the Print command in the File menu. Then, if you don’t want to print the collapsed code, you check the Hide Collapsed Regions box. When the code is printed, any lines that extend beyond the width of the printed page are automatically wrapped to the next line.

## The Code Editor with enlarged text and a highlighted variable

![](img/02fb839fef7d0d6dbcc9389ed7c298da_98_0.png)

## How to zoom in and out of the Code Editor

- If you have a mouse with a scroll wheel, you can zoom in and out of the Code Editor by holding down the Ctrl key as you move the wheel forward and backward.
- Before you can zoom in or out, you must click in the Code Editor to move the focus to that window.
- The current zoom percent is displayed in the lower left corner of the window.

## How to highlight symbols

- If you click on a symbol in your code, all the occurrences of that symbol are highlighted.
- Symbols include the names of variables, classes, objects, properties, and methods.
- To move to the next highlighted symbol, press Ctrl+Shift+Down arrow. To move to the previous highlighted symbol, press Ctrl+Shift+Up arrow.
- To turn the highlighting feature off, use the Tools→Options command to display the Options dialog box. Then, expand the Text Editor node and the C# node, click on the Advanced category, and deselect the Highlight References to Symbol Under Cursor option.

## How to use code snippets

When you add code to an application, you will often find yourself entering the same pattern of code over and over. For example, you often enter a series of if blocks like the ones in the previous figures. To make it easy to enter patterns like these, Visual Studio provides a feature known as code snippets. Code snippets make it easy to enter common control structures like the ones that you'll learn about in chapter 5.

Sometimes, you'll want to insert a code snippet on a blank line of text as shown in figure 3-12. In that case, you can right-click on the blank line in the Code Editor and select the Insert Snippet command from the resulting menu. When you do, a list of folders is displayed, and you can double-click the folder that contains the code snippet you want to insert. To insert a C# code snippet, for example, you can double-click the Visual C# folder. Then, you can select the shortcut name for the code snippet and press the Tab or Enter key to insert the code snippet into the Code Editor.

In this figure, for example, the code snippet named if (not the #if snippet at the top of the list) has been inserted. This snippet contains the start of an if block. Now, you just need to enter a condition within the parentheses and some statements for the if block between the curled braces.

Other times, you'll want to surround existing lines of code with a code snippet. In that case, you can select the code that you want to surround, right-click on that code, and select the Surround With command from the resulting menu. Then, you can select the appropriate snippet. For example, you might want to add an if block around one or more existing statements.

As I mentioned earlier in this chapter, C# 2012 also lets you insert a code snippet from a completion list. If you look back at figure 3-5, for example, you'll see that the tool tip that displayed for the if keyword in the completion list in the first example indicates that the if statement has a code snippet. Then, you can just press the Tab key twice to insert that snippet.

If you find that you like using code snippets, you should be aware that it's possible to add or remove snippets from the default list. To do that, you can choose the Code Snippets Manager command from the Tools menu. Then, you can use the resulting dialog box to remove code snippets that you don't use or to add new code snippets. Be aware, however, that writing a new code snippet requires creating an XML file that defines the code snippet. To learn how to do that, you can consult the documentation for Visual Studio.

Incidentally, if you're new to programming and don't understand the if statements in this chapter, don't worry about that. Instead, just focus on the mechanics of using code snippets. In chapter 5, you'll learn everything you need to know about coding if statements.
