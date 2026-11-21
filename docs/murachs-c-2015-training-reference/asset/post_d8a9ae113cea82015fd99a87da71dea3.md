
## How to display a form as a dialog box

When designing applications that contain two or more forms, it’s common to display a form as a dialog box. A form that’s displayed as a dialog box can also be called a _modal form_. In figure 10-11, for example, you can see a Payment form that’s displayed as a dialog box. This form is displayed when the user clicks the Select Payment button in the Customer form that’s also shown here.

When you create a form that will be displayed as a dialog box, you typically set the form properties as shown in this figure. These property settings prevent the user from changing the size of the form or from closing the form other than by using the controls you provide on the form. Although setting the ControlBox property to false removes the Maximize button from a form, the user can still maximize the form by double-clicking its title bar. That’s why you should also set the MaximizeBox property to false.

If you want to include a standard Close button in the title bar of a dialog box, you can do that too. Just leave the ControlBox property at its default setting of true, and set the MaximizeBox and MinimizeBox properties to false. Then, the title bar will look like the one you’ll see in the dialog box in figure 10-14.

To display a form as a dialog box, you use the new keyword to create a new instance of the form. Then, you call the ShowDialog method of the form object. When you use this method to display a form, the user must respond to the dialog box before the code that follows the ShowDialog method can be executed. This code typically tests the user response to determine what to do next. You’ll learn more about getting the response from a dialog box in the next figure.

In addition to modal forms, an application can also contain _modeless forms_. When you use modeless forms, the user can typically move back and forth between the forms as necessary. In most cases, that gives the user a wider range of possible actions, which means that the program must include code that provides for all of those actions. While this type of form is appropriate for some applications, it can make an application more difficult to develop. That’s why it’s common to use dialog boxes to control the flow of the application and to limit possible user actions.

## The Payment form displayed as a dialog box

![](img/71238040e6ebdb807ff663de9d2d2b61_334_0.png)

## Properties for creating custom dialog boxes

| Property | Description |
|---|---|
| FormBorderStyle | Typically set to FixedDialog to prevent the user from resizing the form by dragging its border. |
| ControlBox | Typically set to false so the control box and the Maximize, Minimize, and Close buttons don't appear in the title bar of the form. |
| MaximizeBox | Typically set to false so the user can't maximize the form by double-clicking the title bar. |
| MinimizeBox | Can be set to false to prevent the Minimize button from being displayed if the ControlBox property is set to true. |

## Code that creates and displays a custom dialog box

```
Form paymentForm = new frmPayment();
paymentForm.ShowDialog();
// execution continues here after the user responds to the dialog box
```

## Description

- If you display a form as a dialog box, the user must respond to the form before continuing to any other forms. A form like this is sometimes referred to as a custom dialog box or a *modal form*.
- You use the ShowDialog method of a form object to display the form as a dialog box. After the user responds to the dialog box, execution continues with the statement that follows the ShowDialog method.

## How to pass data between a form and a custom dialog box

Figure 10-12 shows how to pass data between forms. In particular, it shows how to get the user response to a custom dialog box from the form that displays it, and it shows how to use the Tag property of a dialog box to make data available to the form that displays it.

When you display a form as a dialog box, the ShowDialog method returns a value that indicates how the user responded to the dialog box. This result is determined by the value of the DialogResult property of the form, which can be set to any of the members of the DialogResult enumeration shown in this figure. The first statement shown here, for example, sets the DialogResult property to DialogResult.OK. As soon as this property is set, control returns to the main form.

Another way to set the result of a dialog box is to set the DialogResult property of a button in the dialog box. Then, when the user clicks that button, the DialogResult property of the form is set to the DialogResult property of the button. If, for example, you set the DialogResult property of the Cancel button on the Payment form shown in figure 10-11 to Cancel, that value is returned when the user clicks that button and the dialog box is closed. In that case, no code is required for the Click event of that button unless some additional processing is required.

You can also set the DialogResult property of a button to Cancel by setting the CancelButton property of the form. Then, the Cancel member of the DialogResult enumeration is returned when the user clicks that button. Here again, no code is required for the Click event of the button unless some additional processing is required.

After the DialogResult property is set and control returns to the form that displayed the dialog box, that form can use the DialogResult enumeration to determine how the user responded. To see how this works, take a look at the third example in this figure. Here, the first statement creates an instance of the Payment form. Then, the second statement displays that form using the ShowDialog method and stores the result of that method in a DialogResult variable named selectedButton. Next, an if statement is used to test if the result is equal to DialogResult.OK.

Another way to pass data between a dialog box and another form is to use the Tag property of the dialog box. The second statement in this figure, for example, sets the Tag property of a dialog box to a variable named msg. Note that you must set this property before control returns to the main form.

Once control returns to the main form, you can get the data that was stored in the Tag property as shown in the last statement of the third example. Here, the Text property of a label is set to the value that was stored in the Tag property of the dialog box. Notice that because the Tag property holds an object type, the object must be cast to a string type before it can be assigned to the Text property.

## An enumeration that works with dialog boxes

| Enumeration | Members |
|---|---|
| DialogResult | OK, Cancel, Yes, No, Abort, Retry, Ignore, None |

## The Tag property

| Property | Description |
|---|---|
| Tag | Gets or sets data associated with the form or a control. The Tag property holds a reference to an object type, which means that it can hold any type of data. |

## A statement that sets the DialogResult property of a form

```
this.DialogResult = DialogResult.OK;
```

## A statement that sets the Tag property of a form

```
this.Tag = msg;
```

## Code that uses the result of a dialog box and the Tag property

```
Form paymentForm = new frmPayment();
DialogResult selectedButton = paymentForm.ShowDialog();
if (selectedButton == DialogResult.OK)
    lblPayment.Text = paymentForm.Tag.ToString();
```

## How to use the DialogResult enumeration

- The DialogResult enumeration provides members that represent the values that a dialog box can return. The ShowDialog method returns a member of this enumeration.
- You specify the result value of a custom dialog box by setting its DialogResult property. Or, you can set the DialogResult property of a button in the dialog box. Then, when the user clicks that button, the DialogResult property of the form is set accordingly.
- If you set the CancelButton property of a form to a button on that form, the DialogResult property of that button is automatically set to Cancel.
- After you set the DialogResult property of a dialog box, the form is closed and control is returned to the form that displayed it. If you close a dialog box without setting the DialogResult property, a value of Cancel is returned to the main form.

## How to use the Tag property

- The Tag property provides a convenient way to pass data between forms in a multi-form application. A dialog box can set its Tag property before it returns control to the main form. Then, the main form can get the data from this property and use it as necessary.
- Because the Tag property is an object type, you must explicitly cast it to the appropriate type to retrieve the data it contains. Or, you can use the ToString method to convert the data to a string.
