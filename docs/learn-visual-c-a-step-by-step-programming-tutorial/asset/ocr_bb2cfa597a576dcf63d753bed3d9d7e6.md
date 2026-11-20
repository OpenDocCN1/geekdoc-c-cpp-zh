# # Working With Event Methods

There are two ways to establish event methods for controls – one directly from the form and one using the properties window. Let's look at both. Every control has a **default event method**. This is the method most often used by the control. For example, a button control's default event method is the Click event, since this is most often what we do to a button. To access a control's default event method, you simply double-click the control on the form. For example, if you double-click the button named **btnStart** in the stopwatch project, the bottom of the code window will display: **private void btnStart_Click(object sender, EventArgs e) {**

```
}
```

Let's spend some time looking at this method – all event methods used in Visual C# look just like this. The time spent clarifying things now will be well worth it.

The assigned name for the event method is seen to be **btnStart_Click**. Our naming convention tells us this is the method executed when the user clicks on the **btnStart** button. The method has two arguments: **sender** and **e**. Sender tells the method what control caused the Click event to occur and e gives us some information about the event. Following the header line are a matched set of curly braces ({ }). The code for the event method will go between these two braces.

Though simple and quick, double-clicking a control to establish a control event method will not work if you are not interested in the default event. In that case, you need to use the properties window. Recall we mentioned that the properties window is not only used to establish properties, but also event methods. To establish an event method using the properties window, click on the **Events** button (appears as a lightning

Events button

![](bbox=[0.53, 0.53, 0.85, 0.83])

bolt) in the properties window toolbar:

The active control's events will be listed (the default event will be highlighted):