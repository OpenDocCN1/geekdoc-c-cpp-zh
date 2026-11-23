![](bbox=[0.14, 0.08, 0.51, 0.32])

FIGURE C-7

![](bbox=[0.56, 0.17, 0.94, 0.32])

FIGURE C-8

Click the New button on the Select Condition Editor to add a new rule to the If half of the IfElse activity to determine whether the current time is before noon:

```
System.DateTime.Now.TimeOfDay.Hours < 12
```

Right-click on the activity and select Add Branch to create a third branch to the IfElse activity. Set the condition for this one as you did for the first activity, but use 18 for the value.

Add a Code activity to each of the three sections of the diagram (see Figure C-9). You will use these activities to affect the message that is displayed. Assign the properties as follows:

| ACTIVITY | PROPERTY | VALUE |
|---|---|---|
| codeActivity2 | ExecuteCode | SetMessageMorning |
| codeActivity3 | ExecuteCode | SetMessageAfternoon |
| codeActivity4 | ExecuteCode | SetMessageEvening |

![](bbox=[0.14, 0.6, 0.8, 0.83])

FIGURE C-9

Finally, update the code for the SayGreetings method created earlier to include the new Message variable, and the methods used to set the value.

```
Public class Workflow
    Inherits SequentialWorkflowActivity
    Private Message As String
```