# Another version of the Future Value application

Now that you know how to code methods and work with event handlers, you’re ready to see an enhanced version of the Future Value application. This version uses a private method to calculate the future value, and it uses a single event handler to clear the Future Value text box whenever the user changes the text in any of the other text boxes on the form.

# The event handlers and the CalculateFutureValue method

Figure 6-7 shows the code for the event handlers and CalculateFutureValue method of the Future Value application. This includes the event handlers for the Click events of the Calculate and Exit buttons, and it includes a custom event handler named ClearFutureValue that handles the TextChanged event of the first three text boxes on the form.

The CalculateFutureValue method contains the code that calculates the future value. It’s called by the shaded code in the event handler for the Click event of the Calculate button. This separates the calculation from the other code for the event. In a lengthy event handler, using methods like this can make it easier to code, test, and debug an application. You’ll see more of this in the next chapter.

The ClearFutureValue event handler contains a single statement that sets the text property of the Future Value text box to an empty string. In other words, it clears the future value that’s displayed on the form. Since this event handler is wired to the TextChanged event of the first three text boxes on this form, this code clears the Future Value text box every time the user changes a value in any of the other text boxes. Then, the future value isn’t displayed until the user clicks the Calculate button again. As a result, this code prevents the Future Value text box from displaying a value that isn’t accurate for the values that are displayed in the other text boxes.