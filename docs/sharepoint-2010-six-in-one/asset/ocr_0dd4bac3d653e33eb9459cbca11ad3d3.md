This basic step says when the workflow is initiated, the workflow engine checks to see if the document or list item was created by a member of the HR group. If it was, it starts the approval process. If it was not (“Else”), an e-mail is sent to the managers group.

You can see the idea here of setting up an if (condition) and next setting up a then (action). But obviously there is more to workflows than just a bunch of if/then statements. You will need to define specific details, such as variables, form parameters, and association columns; those are discussed more in a little while.

# Understanding Workflow Components and Terminology

For now, let’s dive into all the terms and concepts you will need to know to create a workflow. You should begin by understanding some of the universal terms. These terms are not affected by workflow type or SharePoint version in any way. Table 15-1 goes over the basic SharePoint workflow terms.

# TABLE 15-1: SharePoint Workflow Terms

| TERM | DEFINITION | EXAMPLE |
| :--- | :--- | :--- |
| Condition | A condition is an expression that indicates something that the workflow needs to test for a true or false result. | If this book is “AWESOME.” |
| Action | An action is the step that needs to be taken if the “condition” is found to be true. | E-mail friends to recommend this book. |
| Local variables | A variable is a data storage location for use inside or in the process of a workflow. This data or variable is only viable for the use in that workflow. | Book Rating could be a variable, where you give people a drop-down list of rating options such as “Awesome,” “Great,” “Good.” |
| Initiation form parameters | Initiation form parameters can be considered a second type of variable in the workflow; they are collected at the start of a workflow. | Fields on the Initiation form that are used to collect data and store them as variables. |
| Workflow step | A workflow step is a way of grouping items together (conditions AND actions). The items within a step will be processed together and in order as they appear. | A workflow step can be: check variable value, then e-mail users, then assign task item to group. This can be done all in one step. |