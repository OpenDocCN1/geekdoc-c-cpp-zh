![](bbox=[0.246, 0.103, 0.752, 0.283])

Fig. 22.25 Results of the Display Query Results app's Titles ending with "How to Program" query.

# 22.6.1 Creating the Display Query Results GUI

Perform the following steps to build the Display Query Results app's GUI.

# Step 1: Creating the Project

Perform the steps in Section 22.5.2 to create a new Windows Forms Application project named DisplayQueryResult in the same solution as the DisplayTable app. Rename the Form1.cs source file to TitlesQueries.cs. Set the Form's Text property to Display Query Results. Be sure to add references to the BooksExamples and EntityFramework libraries, add the connection string to the project's App.Config file and set the DisplayQueryResult project as the startup project.

# Step 2: Creating a DataGridView to Display the Titles Table

Follow Steps 1 and 2 in Section 22.5.3 to create the data source and the DataGridView. For this example, select the Title class (rather than Author) as the data source, and drag the Title node from the Data Sources window onto the form. Remove the Authors column from the DataGridView, as it will not be used in this example.

# Step 3: Adding a ComboBox to the Form

In Design view, add a ComboBox named queriesComboBox below the DataGridView on the form. Users will select which query to execute from this control. Set the ComboBox's Dock property to Bottom and the DataGridView's Dock property to Fill.

Next, you'll add the names of the queries to the ComboBox. Open the ComboBox's String Collection Editor by right clicking the ComboBox and selecting Edit Items... You also can access the String Collection Editor from the ComboBox's smart tag menu. A smart tag menu provides you with quick access to common properties you might set for a control (such as the MultiLine property of a TextBox), so you can set these properties directly in Design view, rather than in the Properties window. You can open a control's smart tag menu by clicking the small arrowhead

![](bbox=[0.196, 0.867, 0.23, 0.887])

that appears in the control's upper-right corner in Design view when the control is selected. In the String Collection Editor, add the following three items to queriesComboBox— one for each of the queries we'll create: