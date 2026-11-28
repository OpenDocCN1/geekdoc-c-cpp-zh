# # Tutorial 4-2: Completing the Payroll with Overtime Application

> VideoNote
Tutorial 4-2:
Completing the Payroll with Overtime application

At a particular business, if an employee works more than 40 hours in a week, it is said that the employee has worked *overtime*. For example, an employee that has worked 45 hours in a week has worked 5 overtime hours. Employees that work overtime get paid their regular hourly pay rate for the first 40 hours plus 1.5 times their regular hourly pay rate for all hours over 40. In this tutorial, you will complete a payroll application that calculates an employee’s gross pay, including overtime pay.

The application allows the user to enter the number of hours worked and the hourly pay rate into TextBoxes. When the user clicks a button, the gross pay is calculated in the following manner:

```
If the hours worked is greater than 40:
    base pay = hourly pay rate × 40
    overtime hours = hours worked – 40
    overtime pay = overtime hours × hourly pay rate × 1.5
    gross pay = base pay + overtime pay
```

```
Else:
    gross pay = hours worked × hourly pay rate
```

To save time, the project has already been started for you, and the application’s form has already been created. To complete the project, follow the steps in this tutorial.

**Step 1:** Start Visual Studio. Open the project named *Payroll with Overtime* in the *Chap04* folder of this book’s Student Sample Programs.

**Step 2:** Open the Form1 control in the *Designer*. The form is shown, along with the names of the important controls, in Figure 4-9.

# **Figure 4-9** The Payroll with Overtime form

![](bbox=[0.336, 0.593, 0.756, 0.793])

**Step 3:** Now, you will create the Click event handlers for the Button controls. At the end of this tutorial, Program 4-2 shows the completed code for the form. You will be instructed to refer to Program 4-2 as you write the event handlers.
In the Designer, double-click the `calculateButton` control. This opens the code editor, and you see an empty event handler named `calculateButton_Click`. Complete the `calculateButton_Click` event handler by typing the code shown in lines 22–69 in Program 4-2.