# How to start an Entity Data Model
with the Entity Data Model Wizard

The easiest way to create an Entity Data Model is to use the Entity Data
Model Wizard. This is summarized in figure 24-2.

To start the Entity Data Model Wizard, you can use any of the standard
techniques to display the Add New Item dialog box. From this dialog box, you
select the ADO.NET Entity Data Model template, and then enter the name you
want to use for the model.

When you click the Add button, the first step of the wizard is displayed.
You can see this dialog box at the top of this figure. It lets you choose one of
four ways to create the data model. The first option creates the data model from
an existing database and then lets you work with it using the Entity Framework
Designer. You'll learn about this designer later in this chapter. The second
technique creates an empty data model and then lets you use the designer to
design it from scratch. The third option creates an empty data model and then
lets you write the code for the model from scratch. And the fourth option creates
a data model from an existing database and then lets you work with it using
code. In this chapter, you'll learn how to use the first option.

The second step of the wizard that's shown in this figure lets you specify the
database connection you want to use. If the connection already exists, you can
select it from the drop-down list. In this example, I selected the connection to the
MMABooks database file that I've used throughout this book. In the connection
string that was generated, you can see that the string includes the names of the
conceptual model, the storage model, and the mappings, as well as information
about the provider and the database to be accessed.

If the connection you need doesn't already exist, you can click the New
Connection button and then use the Connection Properties dialog box that's
displayed. This dialog box is identical to the dialog box that's displayed when
you create a new connection from the Data Source Configuration Wizard, which
you used in chapters 18 and 19.