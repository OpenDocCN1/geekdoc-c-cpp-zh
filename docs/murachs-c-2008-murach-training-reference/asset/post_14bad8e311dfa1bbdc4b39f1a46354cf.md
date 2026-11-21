
## A member list that's displayed in the Code Editor window

![](img/d01353d46586237b3644ce924377c2d1_78_0.png)

## The syntax for referring to a member of an object or class

```
objectName->MemberName
ClassName::MemberName
```

## Statements that refer to properties

| Code | Description |
|---|---|
| `txtTotal->Text = "10";` | Assigns a string holding the number 10 to the Text property of the text box named txtTotal. |
| `txtTotal->ReadOnly = true;` | Assigns the true value to the ReadOnly property of the text box named txtTotal so the user can't change the text box contents. |

## Statements that refer to methods

| Code | Description |
|---|---|
| `txtMonthlyInvestment->Focus();` | Uses the Focus method to move the focus to the text box named txtMonthlyInvestment. |
| `this->Close();` | Uses the Close method to close the form that contains the statement. In this example, this is a keyword that is used to refer to the current instance of the class. |
| `Convert::ToDouble(txtSubTotal->Text);` | Uses the ToDouble method of the Convert class to convert a string value to a double value. |

## Code that refers to an event

| Code | Description |
|---|---|
| `btnExit->Click` | Refers to the Click event of a button named btnExit. |

## How to enter member names when working in the Code Editor

- To display a list of the available members for a class, type the class name followed by a double colon (::). For an object, type the name followed by an arrow (->). Then, you can type one or more letters of the member name, and the Code Editor will select the first entry in the list that matches those letters. Or, you can scroll down the list to select the member you want. Once it's selected, press the Tab or Enter key to insert the member into your code.
- If a member list isn't displayed, select the Tools->Options command to display the Options dialog box. Then, expand the Text Editor group, select the C++ category, and check the Auto List Members and Parameters Information boxes.

## How an application responds to events

Windows Forms applications are event-driven. That means they work by responding to the events that occur on objects. To respond to an event, you code a special type of method known as an event handler. When you do that, Visual Studio generates a statement that connects, or wires, the event handler to the event. This is called event wiring, and it’s illustrated in figure 3-3.

In this figure, the user clicks the Exit button on the Invoice Total form. Then, Visual Studio uses the statement it generated to wire the event to determine what event handler to execute in response to the event. In this case, the btnExit_Click event is wired to the method named btnExit_Click, so this method is executed. As you can see, this event handler contains a single statement that uses the Close method to close the form.

This figure also lists some common events for controls and forms. One control event you’ll respond to frequently is the Click event. This event occurs when the user clicks an object with the mouse. Similarly, the DoubleClick event occurs when the user double-clicks an object.

Although the Click and DoubleClick events are started by user actions, that’s not always the case. For instance, the Enter and Leave events typically occur when the user moves the focus to or from a control, but they can also occur when code moves the focus to or from a control. Similarly, the Load event of a form occurs when a form is loaded into memory. For the first form of an application, this typically happens when the user starts the application. And the Closed event occurs when a form is closed. For the Invoice Total form presented in this figure, this happens when the user selects the Exit button or the Close button in the upper right corner of the form.

In addition to the events shown here, most objects have many more events that the application can respond to. For example, events occur when the user positions the mouse over an object or when the user presses or releases a key. However, you don’t typically respond to those events.

### Event: The user clicks the Exit button

![](img/d01353d46586237b3644ce924377c2d1_80_0.png)

### Wiring: The application determines what method to execute

```
this->btnExit->Click += gcnew System::EventHandler(this,
&frmInvoiceTotal::btnExit_Click);
```

### Response: The method for the Click event of the Exit button is executed

```
private: System::Void btnExit_Click(System::Object^ sender,
System::EventArgs^ e)
{
    this->Close();
}
```

## Common control events

| Event | Occurs when... |
| :--- | :--- |
| Click | ...the user clicks the control. |
| DoubleClick | ...the user double-clicks the control. |
| Enter | ...the focus is moved to the control. |
| Leave | ...the focus is moved from the control. |

## Common form events

| Event | Occurs when... |
| :--- | :--- |
| Load | ...the form is loaded into memory. |
| Closing | ...the form is closing. |
| Closed | ...the form is closed. |

## Concepts

- Windows Forms applications work by responding to events that occur on objects.
- To indicate how an application should respond to an event, you code an *event handler*, which is a special type of method that handles the event.
- To connect the event handler to the event, Visual Studio automatically generates a statement that wires the event to the event handler. This is known as *event wiring*.
- An event can be an action that’s initiated by the user like the Click event, or it can be an action initiated by program code like the Closed event.

## How to add code to a form

Now that you understand some of the concepts behind object-oriented coding, you're ready to learn how to add code to a form. Because you'll learn the essentials of the C++ language in the chapters that follow, though, I won't focus on the coding details right now. Instead, I'll focus on the concepts and mechanics of adding the code to a form.

## How to create an event handler for the default event of a form or control

Although you can create an event handler for any event of any object, you're most likely to create event handlers for the default events of forms and controls. So that's what you'll learn to do in this chapter. Then, in chapter 6, you'll learn how to create event handlers for other events.

To create an event handler for the default event of a form or control, you double-click the object in the Form Designer. Then, Visual Studio opens the Code Editor, generates a method declaration for the default event of the object, and places the insertion point on a blank line between the opening and closing braces of that declaration. As a result, you can immediately start typing the C++ statements that you want to include in the body of the method.

To illustrate, figure 3-4 shows the code that was generated when I double-clicked the Calculate button on the Invoice Total form. In this figure, the code for the form is stored in a file named frmInvoiceTotal.h. In addition, the name of the method is the name of the object (btnCalculate), an underscore, and the name of the event (Click). The statement that wires the Click event of this button to this event handler is stored within the Windows Form Designer code region of the same file.

Before you start an event handler for a control, you should set the Name property of the control as described in chapter 2. That way, this name will be reflected in the method name of the event handler as shown in this figure. If you change the control name after starting an event handler for it, Visual Studio will change the name of the object in the event wiring, but it won't change the name of the object in the method name. And that can be confusing when you're first learning C++.

You can also avoid modifying the method declaration that's generated for you when you create an event handler. In chapter 6, you'll learn how to modify the method declaration. But for now, you should leave the method declaration alone and focus on adding code within the body of the method.

## How to delete an event handler

If you add an event handler by mistake, you can't just delete it. If you do, you'll get errors when you try to run the application. These errors will be
