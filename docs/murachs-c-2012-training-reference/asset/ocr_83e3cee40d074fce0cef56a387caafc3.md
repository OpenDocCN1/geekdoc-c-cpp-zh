# How to work with events and delegates

In chapter 3, you learned how to generate the event handler for the default event of a control by double-clicking on the control in the Form Designer. Now, you'll learn how to create an event handler for any form or control event. In addition, you'll learn more about how event wiring works, and you'll learn how to handle two or more events with the same event handler.

# How to generate an event handler for any event

Figure 6-6 shows how to generate an event handler for any event of a form or control. To do that, you select the form or control in the Form Designer and then click the Events button in the Properties window. When you do, a list of events for that form or control is displayed. In this figure, for example, you can see a list of the events for the first text box on the Future Value form. Below the list of events, you can see a short description of the highlighted event.

To generate a handler for any of these events, you can double-click on the event in this list. Then, Visual Studio will generate the method declaration for the event handler along with a statement that wires the method to the event handler (as you'll see in the next figure). When you use this technique, Visual Studio will give the event handler a name that combines the name of the control and the name of the event. For example, if you double-click the Validating event for the Monthly Investment text box, Visual Studio will generate an event handler with this name:

```
txtMonthlyInvestment_Validating
```

If you want to generate an event handler with a name other than the default, you can do that by entering the name next to the event in the Properties window. Then, when you press the Enter key, Visual Studio will create an event handler with that name. In most cases, you'll use this technique only when you generate an event handler that will be used to handle more than one event. You'll learn more about that in figure 6-8.

If you look through the list of events for a form or a control, you'll see that there are many events for each one. For instance, there are more than 50 events for a text box and more than 70 events for a form. In practice, though, you'll use just a few events for each form or control. As you go through this book, you'll be introduced to the ones that are commonly used.