# How to develop MDI applications

If the application you're developing requires multiple instances of one or more forms, you may want to use a multiple-document interface. That way, you can create a parent form that acts as a container for all of the child forms. Then, you can provide a Window menu to make it easier to display and manage the child forms.

# How to create parent and child forms

Figure 24-6 shows the design of a parent form for the Financial Calculations application that provides File and Window menus to access its child forms. To create parent and child forms, you begin by adding standard Windows forms to your project. Then, you set the IsMdiContainer property of the parent form to true to identify it as the parent form, and you set the MdiParent property of the child forms to the name of the parent form.

To do that, you can use the Form Designer to set the IsMdiContainer property at design-time, and you can use the Code Editor to write code that sets the MdiParent property at runtime. In the next figure, you'll learn how to write this code, and you'll learn how to write code that uses the ActiveMdiChild property and the LayoutMdi method.