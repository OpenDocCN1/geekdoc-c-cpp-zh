# ## 12.1 Creating Prompts for Data Values

Prompts allow you to develop projects that are flexible. When you run a project that uses a prompt, a box will appear asking you to specify a value for that prompt. The project will be run using the value you enter. This allows you to create one project that can generate many different results.

There are four ways you can use prompts: in the filter condition of a query, in a task, in a SAS program, or in the condition of a process flow. The example in this section creates a data value prompt that will be used in a query in the next section. The rest of this chapter shows how to create and use other kinds of prompts.

It may be helpful to know that prompts have other names. In SAS Enterprise Guide 4.1, prompts were called parameters. SAS programmers generally refer to prompts as macro variables.

![](bbox=[0.624, 0.232, 0.835, 0.373])

To create prompts, you use the **Prompt Manager**. The Prompt Manager shares the Resources pane with other windows. To open the Prompt Manager, click the Prompt Manager icon in the Resources pane. You can also open the Prompt Manager from the **View** menu, or by clicking **Prompt Manager** in the Query Builder. In the Prompt Manager, click **Add** to open the Add New Prompt window.

![](bbox=[0.453, 0.391, 0.841, 0.768])

**Naming the prompt** On the **General** tab of the Add New Prompt window, you specify a **Name**, **Displayed text**, and an optional **Description** for the new prompt. The name must be 32 characters or fewer in length; start with a letter or underscore; and contain only letters, numerals, and underscores. When you use the prompt, you will see the displayed text and the description, but not the name.