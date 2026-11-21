chapter, a WPF form actually contains a Grid control, and the other controls are placed in this Grid. If you expand the Grid node in the Document Outline window, the other controls appear. As you click each of the controls on the form, the name of the control is highlighted in the Document Outline window. Similarly, if you select a control in the Document Outline window, the corresponding selection is made in the Design View window. If you hover the mouse over a control in the Document Outline window, an image of the control (and any child controls that the control contains) appears.

+   3. On the form, click the two TextBox controls in which the user types numbers. In the Document Outline window, verify that they are named lhsOperand and rhsOperand. (You can see the name of a control in the parentheses to the right of the control.)

When the form runs, the Text property of each of these controls holds the values that the user enters.

+   4. Toward the bottom of the form, verify that the TextBox control used to display the expression being evaluated is named expression and that the TextBox control used to display the result of the calculation is named result.

+   5. Close the Document Outline window.

+   6. Display the code for the MainWindow.xaml.cs file in the Code and Text Editor window.

+   7. In the Code and Text Editor window, locate the subtractValues method. It looks like this:

```
private void subtractValues()
{
    int lhs = int.Parse(lhsOperand.Text);
    int rhs = int.Parse(rhsOperand.Text);
    int outcome;
    outcome = lhs - rhs;
    expression.Text = lhsOperand.Text + " - " + rhsOperand.Text;
    result.Text = outcome.ToString();
}
```

The first statement in this method declares an int variable called lhs and initializes it with the integer corresponding to the value typed by the user in the lhsOperand text box. Remember that the Text property of a text box control contains a string, so you must convert this string to an integer before you can assign it to an int variable. The int data type provides the int.Parse method, which does precisely this.

The second statement declares an int variable called rhs and initializes it to the value in the rhsOperand text box after converting it to an int.

The third statement declares an int variable called outcome.

The fourth statement subtracts the value of the rhs variable from the value of the lhs variable and assigns the result to outcome.

The fifth statement concatenates three strings indicating the calculation being performed (using the plus operator, +) and assigns the result to the expression.Text property. This causes the string to appear in the expression text box on the form.