# The code that's generated for a new form

Figure 10-8 shows the code that Visual Studio generates for a new form. This shows that the name you specify for the form in the Add New Item dialog box is used within the generated code. First, it's used twice in the frmPayment.cs file. Then, it's used in the frmPayment.Designer.cs file that contains more generated code for the form.

Notice that the code in both of these files is stored in a namespace named Payment, which is the same as the name of the project. You can see this name in the title bar of the Add New Item dialog box in the previous figure. By default, all new forms that you add to a project will be stored in a namespace with the same name as the project, which is usually what you want.

The second example in this figure shows the code that Visual Studio generates if you double-click on a form in the Form Designer. This code consists of an event handler for the Load event of the form and a statement that wires this event handler to the Load event. The name of the form is used two more times by this generated code. First, it's used in the method declaration for the event handler. Then, it's used in the statement that wires this method to the Load event.

Since Visual Studio uses the name of the form when it generates code, it makes sense to specify the name you want to use in the Add New Form dialog box. If you don't, however, you can modify this code by changing the name of the form as described in the next figure.