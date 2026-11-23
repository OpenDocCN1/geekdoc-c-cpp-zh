method from the list.

To the right of the drop-down list is a button that takes you to the unit test definition. By default, the unit tests are generated, compiled, and run from memory. There is no project added to your solution. However, if you click on the Go to Definition button, a unit test project is added, and the unit test code file is opened for you to modify. At this point, if you wish to modify the generated unit test, you are able to do so, and future executions of the IntelliTest will respect and remember your changes.

To get a sense of the level of analysis that the IntelliTest process performed to generate these tests, consider Figure 10-14, which shows the person parameter value more completely.

![](bbox=[0.11, 0.36, 0.88, 0.63])

# FIGURE 10-14

You can see a second view of the generated unit tests in Figure 10-15. To get to this point, the Events option was selected from the Views drop-down in the middle of the dialog. This view contains a list of events that took place when the unit tests were generated. If IntelliTest had a problem, that event appears with a warning symbol in the left. The first row in Figure 10-15 contains such an event. In this case, the generation process had to guess how to create a Subscription class. When you select the row, on the right is the way IntelliTest decided to address the problem. If you're happy with the solution, you click on the Suppress button (to the left of the Warnings in the toolbar) to