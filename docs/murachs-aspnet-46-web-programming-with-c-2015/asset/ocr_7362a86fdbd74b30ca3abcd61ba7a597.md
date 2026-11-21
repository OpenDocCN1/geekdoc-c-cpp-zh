22. Enter the code for the CalculateFutureValue method that’s shown in figure 2-17. When you’re ready to add the for loop, right-click, select Visual C# from the shortcut menu, and select the for snippet. Then, finish the coding for this method.

23. In the aspx file, in Design view, double-click on the Calculate button to start an event handler for the Click event of that button. Next, type “if” and then press the Tab key twice to insert the snippet for the if statement. Then, enter the code for this event handler. This method should call the CalculateFutureValue method as in figure 2-17. Then, test this code.

24. If necessary, fix any design or coding problems that remain. When you’re through, the application should work the way you want it to.

# Do more testing and experimenting

25. Set the EnableViewState property of the drop-down list to False, and test the application to see what happens. When an exception occurs, stop the application and reset the property.

26. Set the EnableClientScript property for all four validators to False so the validation will only be done on the server. Then, test the application to make sure that the validation still works. When you’re through testing, end the application and reset these properties.

27. Run the application again, and use the technique in figure 2-19 to review the HTML that’s sent to the browser. There, you can see the HTML that’s generated for the web form, the input element with the “hidden” type that’s used for view state, and the script elements that contain the JavaScript that’s used for client-side validation.

28. When you’re through experimenting, close the project. Then, close Visual Studio.