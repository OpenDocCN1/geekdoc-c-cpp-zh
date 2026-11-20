

## Exercise 3

## Mailing List

Build an application that accepts a person's name, address, city, state and zip for use in a mailing list. Use a class to describe each person and develop a new text control that can accept just letters, just numbers or both.

## 4. Exploring the Visual C# Toolbox

## Review and Preview

We have now learned the three steps in developing a Windows application, have been introduced to the Visual C# language and seen some object-oriented programming concepts.

In this class, we begin a journey where we look at each tool in the Visual C# toolbox. We will revisit some tools we already know and learn a lot of new tools. Examples of how to use each control will be presented.

## Method Overloading

As we delve further into Visual C#, we will begin to use many of its built-in methods for dialog boxes, drawing graphics, and other tasks. Before using these methods (we will use the MessageBox method soon), you need be aware of an object-oriented concept known as **overloading**. We were briefly introduced to this idea in the last chapter.

Overloading lets a method vary its behavior based on its input arguments. Visual C# will have multiple methods with the same name, but with different argument lists. The different argument lists may have different numbers of arguments and different types of arguments.

What are the implications of overloading? What this means to us is that when using a Visual C# method, there will be several different ways to use that method. In these notes, we will show you a few ways, but not all. You are encouraged to use on-line help to investigate all ways to use a method.

Another implication is that, when typing code for a method, the Intellisense feature of the Visual C# IDE will appear with a drop-down list of all implementations of a particular method. As you type in your implementation, Intellisense adjusts to the particular form of the method it “thinks” you are using. Suggestions are made for possible arguments – it’s like magic! Sometimes, Intellisense guesses right, sometimes not. You must insure the implementation is the one you desire. If, after typing in a method use, Intellisense does not recognize it as proper usage, it will be flagged with an error indication (underlined) and you are given some direction for correcting the error.

**Overloading** is a powerful feature of Visual C#. You will quickly become accustomed to using multiple definitions of methods and how Intellisense interacts with you, the programmer.

## MessageBox Dialog

One of the most often used methods in Visual C# is the **MessageBox** object. This object lets you display messages to your user and receive feedback for further information. It can be used to display error messages, describe potential problems or just to show the result of some computation. The **MessageBox** object is versatile, with the ability to display any message, an optional icon, and a selected set of Button buttons. The user responds by clicking a button in the message box. You've seen message boxes if you've ever used a Windows application. Think of all the examples you've seen. For example, message boxes are used to ask you if you wish to save a file before exiting and to warn you if a disk drive is not ready. For example, if while writing these notes in Microsoft Word, I attempt to exit, I see this message box:

![](img/da3db8c23c9184c7b36b2733f0aad18a_344_0.png)

In this message box, the different parts that you control have been labeled. You will see how you can format a message box any way you desire.

To use the **MessageBox** object, you decide what the **Text** of the message should be, what **Caption** you desire, what **Icon** and **Buttons** are appropriate, and which **DefaultButton** you want. To display the message box in code, you use the MessageBox Show method.

The MessageBox object is **overloaded** with several ways to implement the **Show** method. Some of the more common ways are:

- MessageBox.Show(Text);
- MessageBox.Show(Text, Caption);
- MessageBox.Show(Text, Caption, Buttons);
- MessageBox.Show(Text, Caption, Buttons, Icon);
- MessageBox.Show(Text, Caption, Buttons, Icon, DefaultButton);

**DefaultButton** is omitted, the first button is default. If **Icon** is omitted, no icon is displayed. If **Buttons** is omitted, an 'OK' button is displayed. And, if **Caption** is omitted, no caption is displayed.

You decide what you want for the message box **Text** and **Caption** information (string data types). The other arguments are defined by Visual C# predefined constants. The **Buttons** constants are defined by the **MessageBoxButtons** constants:

| Member | Description |
|---|---|
| AbortRetryIgnore | Displays Abort, Retry and Ignore buttons |
| OK | Displays an OK button |
| OKCancel | Displays OK and Cancel buttons |
| RetryCancel | Displays Retry and Cancel buttons |
| YesNo | Displays Yes and No buttons |
| YesNoCancel | Displays Yes, No and Cancel buttons |

The syntax for specifying a choice of buttons is the usual dot-notation: **MessageBoxButtons.Member**

So, to display an OK and Cancel button, the constant is: **MessageBoxButtons.OKCancel**

You don't have to remember this, however. When typing the code, the Intellisense feature will provide a drop-down list of button choices when you reach that argument! Again, like magic! This will happen for all the arguments in the MessageBox object.

The displayed Icon is established by the **MessageBoxIcon** constants:

| Member | Description |
| :--- | :--- |
| IconAsterisk | Displays an information icon |
| IconInformation | Displays an information icon |
| IconError | Displays an error icon (white X in red circle) |
| IconHand | Displays an error icon |
| IconNone | Display no icon |
| IconStop | Displays an error icon |
| IconExclamation | Displays an exclamation point icon |
| IconWarning | Displays an exclamation point icon |
| IconQuestion | Displays a question mark icon |

To specify an icon, the syntax is:

**MessageBoxIcon.Member**

Note there are eight different members of the **MessageBoxIcon** constants, but only four icons (information, error, exclamation, question) available. This is because the current Windows operating system only offers four icons. Future implementations may offer more.

When a message box is displayed, one of the displayed buttons will have focus or be the default button. If the user presses <Enter>, this button is selected. You specify which button is default using the **MessageBoxDefaultButton** constants:

| Member | Description |
| :--- | :--- |
| Button1 | First button in message box is default |
| Button2 | Second button in message box is default |
| Button3 | Third button in message box is default |

To specify a default button, the syntax is:

**MessageBoxDefaultButton.Member**

The specified default button is relative to the displayed buttons, left to right. So, if you have Yes, No and Cancel buttons displayed and the second button is selected as default, the No button will have focus (be default).

When you invoke the Show method of the MessageBox object, the method returns a value from the DialogResult constants. The available members are:

| Member | Description |
| :--- | :--- |
| Abort | The Abort button was selected |
| Cancel | The Cancel button was selected |
| Ignore | The Ignore button was selected |
| No | The No button was selected |
| OK | The OK button was selected |
| Retry | The Retry button was selected |
| Yes | The Yes button was selected |

MessageBox Example: This little code snippet (the first line is very long): if (MessageBox.Show("This is an example of a message box", "Message Box Example", MessageBoxButtons.OKCancel, MessageBoxIcon.Information, MessageBoxDefaultButton.Button1) == DialogResult.OK) {

```
// everything is OK
}
else
{
    // cancel was pressed
}
```

displays this message box:

![](img/da3db8c23c9184c7b36b2733f0aad18a_346_0.png)

Of course, you would need to add code for the different tasks depending on whether OK or Cancel is clicked by the user.

Another MessageBox Example: Many times, you just want to display a quick message to the user with no need for feedback (just an OK button). This code does the job: MessageBox.Show("Quick message for you.", "Hey You!"); The resulting message box:

