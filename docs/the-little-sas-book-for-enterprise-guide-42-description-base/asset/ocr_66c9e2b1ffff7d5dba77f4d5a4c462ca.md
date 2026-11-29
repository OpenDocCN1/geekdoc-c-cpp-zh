# ## 12.7 Using Prompts in Project Conditions

A project condition is an expression that is evaluated by SAS Enterprise Guide at run time. Any item that you can run in SAS Enterprise Guide can have a project condition associated with it. If the condition is true, then that item will run. If it is not true, then that item will not run.

Project conditions can be based on the value of a prompt, on a data value, or on the date or time when the project runs. So, for example, you could have a query that runs only if you choose it from a list of options, or a data set that is exported whenever a particular data value appears, or a report that runs only on Wednesdays. The example in this section creates a project condition based on the text value prompt created in the preceding section.

The project in this example contains three items that can be run: two List Data tasks and a Summary Tables task. The two List Data tasks have been renamed as Malia's List Data and Carlos' List Data. The project condition will prompt the user to choose which of the two List Data tasks to run.

![](bbox=[0.55, 0.218, 0.83, 0.439])

To apply a project condition to an item in a Process Flow, right-click the icon for that item, and select Condition ▶ Add from the pop-up menu. A Conditional Processing window will open. For this example, the Conditional Processing window has been opened by right-clicking the icon for Malia's List Data.

In the Conditional Processing window, click Add to open the Add a Condition window.

![](bbox=[0.445, 0.473, 0.833, 0.775])