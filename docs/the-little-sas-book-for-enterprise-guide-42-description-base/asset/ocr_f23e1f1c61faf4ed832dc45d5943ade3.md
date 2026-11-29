Project conditions do not have to use prompts. Instead of depending on prompts, the condition could depend on the current date or time, or on a value in your data. In those cases, the Process Flow would simply run without prompting for any user input.

If the condition uses a prompt, then, when you run it, a window will open allowing you to specify a value for the prompt. In this example, the prompt is **Choose a report to run**, and it has two possible values. This is the text prompt that was created in section 12.6. The value **Report for Malia** is being selected. When you are satisfied with your choice, click **Run**.

![](bbox=[0.389, 0.186, 0.84, 0.414])

Here is the Process Flow after the project has run.

![](bbox=[0.201, 0.459, 0.694, 0.727])

You can see that Malia’s List Data task has a check mark in the corner, and that Carlos’ List Data task has an X. These condition indicators show that the first task ran, but the second one did not. Since the Summary Tables task is not part of the condition, it will always run. Every time you open a project with conditions, all the condition indicators will be set back to waving flags.