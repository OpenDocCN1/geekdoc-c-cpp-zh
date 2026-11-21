# Add the code for the startup form and fix other coding issues

+   6. Add code to the startup form that responds to the Click events of the three buttons. The event handlers for the two Calculate buttons should create an instance of the Future Value or Depreciation form and then display that form.
+   7. Change the Exit button on the Future Value form to a Close button.
+   8. If you were to run the application at this point, you would have build errors because the three forms are in different namespaces. One way to fix this problem is to add using directives at the beginning of the startup form that import the FutureValue and Depreciation namespaces. Do that now.
+   9. Run and test the application. When the startup form is displayed, use it to display multiple versions of the Future Value and Depreciation forms. Make sure the Close button on each form works properly, and make sure the Exit button on the startup form closes all open forms.
+   10. Another way to fix the namespace problem is to change the namespaces for the FutureValue and Depreciation forms and the Validator class to FinancialCalculations so all three forms are in the same namespace. To test that, delete the using directives you added in step 8, change the namespaces, and run the application again.
+   11. Close this version of the Financial Calculations project.

# Exercise 25-2 Create the MDI application

In this exercise, you’ll create the MDI version of the Financial Calculations application.

# Convert the SDI application to an MDI application

+   1. Create a copy of the FinancialCalculationsSDI folder. Rename this folder FinancialCalculationsMDI and store it in the C:\C# 2015\Chapter 25 folder.
+   2. Display the form named frmMain in Design view and delete all controls from this form. Then, set the IsMdiContainer property of the Financial Calculations form to true to identify it as the parent form, and resize the form so it’s large enough to hold several child forms.

# Add the File menu to the parent form

+   3. Add a MenuStrip control to the form, and note that it’s displayed in the Component Designer tray at the bottom of the Form Designer. Also notice that a box with the words “Type Here” appears at the top of the form.
+   4. Use the Menu Designer to add the File menu with four menu items that will display a new Future Value form, display a new Depreciation form, close the active child form, and exit from the application. Include access keys if you like. Then, use the Menu Designer to name these menu items mnuNewFutureValue, mnuNewDepreciation, mnuClose, and mnuExit, and include a separator bar between the Close and Exit items.