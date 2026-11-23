Each of these is covered in more detail in the subsequent sections.

# ReadyRoll Core

One of the most common tasks for developers is making changes to a database. That's a task that is fraught with challenges. Some developers make the changes directly against the database. This makes it challenging to track which changes have been made and to propagate those changes to QA or production systems. Other developers spend a great deal of effort maintaining migration scripts, for both data and schema, to handle the changes that are made to the database during development.

The purpose of ReadyRoll Core is to make the lives of both of these types of developers easier. It provides a mechanism for generating and maintaining the scripts necessary to deploy, migrate, and update databases, both at the data and the schema level.

The starting point is a new SQL Server project. Use File . New . Project to open the New Project dialog. On the left, navigate to the SQL Server node. You should see two project templates, as shown in Figure 2-11.

![](bbox=[0.11, 0.51, 0.88, 0.89])