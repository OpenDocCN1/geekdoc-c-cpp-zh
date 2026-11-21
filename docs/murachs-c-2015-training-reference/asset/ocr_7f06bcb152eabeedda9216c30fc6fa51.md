# Add the code for the Customer form

+   6. Generate the event handlers for the Load event of the Customer form, for the Closing event of the form, and for the Click event of all three buttons. Then, add the global isDataSaved variable, and add the code for these events as shown in figure 10-17.

+   7. Generate an event handler named DataChanged for the SelectedIndexChanged event of the Customer Name combo box. Then, wire this event handler to the TextChanged event of the Payment Method label, and add the code to this event handler so it sets the isDataSaved variable to false.

+   8. Add the SaveData and IsValidData methods.

+   9. Test the Customer form to make sure that it works properly. At this point, you should be able to display the Payment form, but it won’t work correctly since you haven’t added any code to it.

# Add the code for the Payment form

+   10. Generate the event handlers for the Load event of the Payment form and for the Click event of the OK button. Then, add the code for these events as shown in figure 10-18.

+   11. Generate an event handler named Billing_CheckChanged for the CheckChanged event of the Credit Card radio button. Then, wire this event handler to the CheckChanged event of the Bill Customer radio button, and add the code for this event handler.

+   12. Add the EnableControls, DisableControls, IsValidData, and SaveData methods.

+   13. Test the program to be sure that it works as described in figure 10-15. When you’re sure it does, close the project.

# Exercise 10-2 Enhance the Future Value application

This exercise will guide you through the process of adding a combo box and a list box to the Future Value application.

# Open the Future Value application and add two controls

+   1. Open the application that’s in the C:\C# 2015\Chapter 10\FutureValue directory.

+   2. Delete the Number of Years text box and replace it with a Number of Years combo box. Then, delete the Future Value text box and replace it with a Future Values list box.

# Add the code that works with the controls

+   3. Generate the event handler for the Load event of the form. Then, add code that loads the numbers 1 through 20 in the Number of Years combo box, and add code that selects 3 as the default number of years.