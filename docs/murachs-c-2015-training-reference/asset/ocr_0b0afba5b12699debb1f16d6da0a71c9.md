# How to work in break mode

By default, an application will enter *break mode* when it encounters an exception that isn't handled. You can also enter break mode by using one of the other techniques listed in figure 11-2.

When you enter break mode after an unhandled exception occurs, the statement that was executing is highlighted and the Exception Assistant is displayed as shown in this figure. Then, you can use the Exception Assistant to try to determine the cause of the exception. In addition, you can use data tips to display the values of variables and properties. You can also look in the Locals window to see the values of the variables within the current scope. You'll learn more about working with data tips and the Locals window in a moment.

# How to use the Edit and Continue feature

The *Edit and Continue* feature lets you make a change to the code for an application while you're in break mode and then continue running the application. If, for example, you realize that a calculation is wrong while you're testing an application, you can enter break mode, fix the code for the calculation, and continue running the application to make sure the changed code works correctly.

In some cases, this feature is useful because it lets you fix one or more bugs in a single test run. Often, though, it's just as easy to exit from break mode and end the test run by clicking on the Stop Debugging button in the Debug toolbar. Then, you can fix the bugs and restart the application to test the changes that you've made.