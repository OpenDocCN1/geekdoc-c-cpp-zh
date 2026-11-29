Now, double-click the Check Each Divider activity to edit its properties and nested activities. The design surface changes and zooms into this activity. At the top of the design pane, you can see the Workflow → Prime Number Test → Check Each Divider path indicating where you are in the current workflow.

In the text box near to the ForEach label, set the cycle variable name to divider, then the collection expression in the next text box to primeDividers. (You can set this latter field through the Values property as well.) As a result, this activity will iterate through the elements of primeDividers and makes the current value accessible through the divider variable in body activities.

Drag an If activity to the body of the ForEach and set the Condition to `(NumberToTest Mod divider = 0) And (NumberToTest < divider)`. This condition will check if NumberToTest can be divided with the current divider, and this number is not the divisor itself (in this latter case, NumberToTest is a prime number).

Drag a Sequence to the Then branch of the If activity, and add two Assign activities to its body with the following properties:

+   - (First Activity) To: IsPrime; Value: TestResult.NonPrime

+   - (Second Activity) To: divisorsCount; Value: divisorsCount + 1

The Check Each Divider activity now should look like Figure 11-11. This activity will observe when NumberToTest is not a prime number, and it counts the number of its different prime dividers.

![](bbox=[0.53, 0.29, 0.93, 0.62])

FIGURE 11-11: The Check Each Divider activity

# ## Adding a FlowSwitch Activity

Go back to the Prime Number Test activity (click the related link, which is labeled Flowchart, at the top of the designer pane). Drag a FlowSwitch activity from the Toolbox and drop it somewhere into the empty place among the Check Each Divider and the WriteLine activities. This activity is a representation of a switch statement in C# (Case in Visual Basic). In the popup that appears, leave the default Value to Int32, then set its Expression property to divisorsCount. This activity will branch according to the current value of this expression.

Connect Switch to the WriteLine where text is “This number must be a prime Number.” Click the connection arrow and look at its properties. Uncheck the IsDefaultCase property and set Case to 0. Now, Connect the Switch to the WriteLine activity saying “This number has only one prime divider” and set the link’s Case property to 1. And, finally, connect the Switch to the third WriteLine activity and, in this case, leave the IsDefaultCase property checked. As a result, if the divisorsCount variable is different from 0 and 1, this branch — this WriteLine activity — is executed. Figure 11-12 shows the completed workflow.