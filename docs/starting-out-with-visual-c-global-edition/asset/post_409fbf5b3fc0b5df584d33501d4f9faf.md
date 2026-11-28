
Step 5: In the Designer, set up the NutritionForm form with the controls shown in Figure 9-33. The foodLabel, caloriesLabel, fatLabel, and carbLabel controls have the following property settings:

- AutoSize is set to False.
- BorderStyle is set to Fixed3D.
- Modifiers is set to Public.

## Figure 9-33 The NutritionForm form

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_614_0.png)

Step 6: Now, you will create the Click event handler for the closeButton control. In the Designer, double-click the closeButton control. This will display the NutritionForm.cs file in the code editor, and you will see an empty event handler named closeButton_Click. Complete the event handler by typing the code shown in lines 21 through 22 in Program 9-10. When the user clicks the closeButton control, this event handler will close the form.

Step 7: Use the tabs at the top of the Designer to switch to MainForm.cs [Design]. This brings up the MainForm in the Designer.

Step 8: Now, you will create the Click event handler for the displayButton control. Double-click the displayButton control. This will display the MainForm.cs file in the code editor, and you will see an empty event handler named displayButton_Click. Complete the event handler by typing the code shown in lines 21 through 48 in Program 9-11. Let's review this code:

Line 22: This statement creates an instance of the NutritionForm class, referenced by the nutriForm variable. Keep in mind that although the form has been created in memory, it has not yet been displayed on the screen.

Line 25: This if statement determines whether the bananaRadioButton control is selected. If so, the statements in lines 27 through 30 use the nutriForm variable to assign values to the Label controls on the NutritionForm form. The values that are assigned are the nutritional values for a banana.

Line 32: If the bananaRadioButton control is not selected, this else if clause determines whether the popcornRadioButton control is selected. If so, the statements in lines 34 through 37 use the nutriForm variable to assign values to the Label controls on the NutritionForm form. The values that are assigned are the nutritional values for one cup of air-popped popcorn.

Line 39: If neither the bananaRadioButton nor the popcornRadioButton controls are selected, this else if clause determines whether the muffinRadioButton control is selected. If so, the statements in lines 41 through 44 use the nutriForm variable to assign values to the Label controls on the NutritionForm form. The values that are assigned are the nutritional values for one large blueberry muffin.

Line 48: This statement displays the NutritionForm on the screen, and transfers control of the application to the form.

Step 9: Switch your view back to the MainForm form in the Designer and double-click the exitButton control. In the code editor, you will see an empty event handler named exitButton_Click. Complete the event handler by typing the code shown in lines 53 through 54 in Program 9-11.

Step 10: Save the project. Then, press Ctrl+F5 on the keyboard, or click the Start Debugging button on the toolbar to compile and run the application. When the application runs, the MainForm should appear, as shown on the left in Figure 9-34. With the 1 banana radio button selected, click the Display Food Facts button. The NutritionForm form should appear, as shown on the right in the figure.

## Figure 9-34 The MainForm and the NutritionForm forms displayed at run time

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_615_0.png)

Step 11: On the NutritionForm, click the Close button. This should close the NutritionForm. Try selecting the other radio buttons on the MainForm form and clicking the Display Food Facts button to see each item's nutritional information. When you are finished, click the Exit button on the MainForm form to end the application.

## Program 9-10 Completed code for the NutritionForm form

```
1 using System;
2 using System.Collections.Generic;
3 using System.ComponentModel;
4 using System.Data;
5 using System.Drawing;
6 using System.Linq;
7 using System.Text;
8 using System.Windows.Forms;
9 
10 namespace Food_Facts
11 {
12     public partial class NutritionForm : Form
13     {
14         public NutritionForm()
15         {
16             InitializeComponent();
17 }
18
19 private void closeButton_Click(object sender, EventArgs e)
20 {
21 // Close the form
22 this.Close();
23 }
24 }
25 }
```

## Program 9-11 Completed code for the MainForm form

```
1 using System;
2 using System.Collections.Generic;
3 using System.ComponentModel;
4 using System.Data;
5 using System.Drawing;
6 using System.Linq;
7 using System.Text;
8 using System.Windows.Forms;
9
10 namespace Food_Facts
11 {
12 public partial class MainForm : Form
13 {
14 public MainForm()
15 {
16 InitializeComponent();
17 }
18
19 private void displayButton_Click(object sender, EventArgs e)
20 {
21 // Create an instance of the NutritionForm class.
22 NutritionForm nutriForm = new NutritionForm();
23
24 // Find the selected radio button.
25 if (bananaRadioButton.Checked)
26 {
27 nutriForm.foodLabel.Text = "1 banana";
28 nutriForm.caloriesLabel.Text = "100";
29 nutriForm.fatLabel.Text = "0.4";
30 nutriForm.carbLabel.Text = "27";
31 }
32 else if (popcornRadioButton.Checked)
33 {
34 nutriForm.foodLabel.Text = "1 cup air-popped popcorn";
35 nutriForm.caloriesLabel.Text = "31";
36 nutriForm.fatLabel.Text = "0.4";
37 nutriForm.carbLabel.Text = "6";
38 }
39 else if (muffinRadioButton.Checked)
40 {
41 nutriForm.foodLabel.Text = "1 large blueberry muffin";
42 nutriForm.caloriesLabel.Text = "385";
43 nutriForm.fatLabel.Text = "9";
44 nutriForm.carbLabel.Text = "67";
45 }
46 }
// Display the NutritionForm.
nutriForm.ShowDialog();
}

private void exitButton_Click(object sender, EventArgs e)
{
    // Close the form.
    this.Close();
}
}
```

## Checkpoint

- 9.25 What steps should you follow to change a form's name?
- 9.26 What steps should you follow to add a new form to a project?
- 9.27 How do you remove a form from a project and delete its file from the disk?
- 9.28 What is the first step in displaying a form?
- 9.29 What happens after a form that has been displayed with the ShowDialog method is closed by the user?

## Key Terms

- accessors
- auto-properties
- binding field
- binding
- class declaration
- class header
- constructor
- default constructor
- instance
- member declarations
- modal form
- modeless form
- Modifiers property
- overloaded
- parameterized constructor
- parameterless constructor
- problem domain
- property
- read-only property
- Show method
- ShowDialog method
- signature
- stale
- value parameter

## Review Questions

## Multiple Choice

1. ______ are not part of class declarations.
   - a. class names
   - b. object names
   - c. class headers
   - d. member declarations

2. You create a class by writing a(n) ______.
   - a. blueprint
   - b. class declaration
   - c. initialization list
   - d. object name

3. The first line of a class declaration is known as the ______.
   - a. class preface
   - b. class title
   - c. class header
   - d. class directive

4. The class's ______ are the statements that define the class's fields, properties, and methods.
   - a. data agents
   - b. body statements
   - c. private definitions
   - d. member declarations

5. A(n) ______ is a method that is automatically executed when an object is created.
   - a. opener
   - b. loader
   - c. constructor
   - d. assembler

6. A(n) ______ is a special type of class member that allows an object to store and retrieve a piece of data.
   - a. property
   - b. asset
   - c. inserter/retriever
   - d. accessory

7. A special set of methods, known as ______, work in conjunction with a private field and allow code outside the class to get the property’s value, and assign values to the property.
   - a. accessors
   - b. imitators
   - c. intermediates
   - d. directives

8. The private field, which is known as the property’s ______, holds any data that is assigned to the property.
   - a. private data
   - b. backing field
   - c. holding value
   - d. masked variable

9. The _____ parameter of the set accessor is automatically created by the compiler, and its data type is the same as that of the property.
   - a. property
   - b. value
   - c. member
   - d. detail

10. A _____ can be read, but it cannot be modified.
    - a. limited property
    - b. temporary value
    - c. field value
    - d. read-only property

11. When the value of an item is dependent on other data and that item is not updated when the other data is changed, what has the value become?
    - a. bitter
    - b. stale
    - c. asynchronous
    - d. moldy

12. A constructor that accepts arguments is known as a(n) _____.
    - a. argumentative constructor
    - b. changeable constructor
    - c. parameterized constructor
    - d. secondary constructor

13. When a method is _____, it means that multiple methods in the same class have the same name but use different types of parameters.
    - a. emulated
    - b. versioned
    - c. threaded
    - d. overloaded

14. The process of matching a method call with the correct method is known as _____.
    - a. sorting
    - b. matching
    - c. styling
    - d. binding
