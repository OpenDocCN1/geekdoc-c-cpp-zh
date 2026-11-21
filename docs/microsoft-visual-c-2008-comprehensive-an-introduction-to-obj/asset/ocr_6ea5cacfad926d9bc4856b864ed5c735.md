11. Dismiss the Form. In the IDE, double-click the Form title bar. The Form1_Load() method appears as follows. (Note that the comment has been divided into three comments and the Fill() method has been divided into two lines so the code fits better on this page.)

```
private void Form1_Load(object sender, EventArgs e)
{
    // TODO: This line of code loads data into the
    // 'honestRalphsUsedCarsDataSet.tblCars' table.
    // You can move, or remove it, as needed.

    this.tblCarsTableAdapter.Fill
        (this.honestRalphsUsedCarsDataSet.tblCars);
}
```

12. Return to Design view. Drag a Button onto the Form, as shown in Figure 14-37. Change its Name property to recordsButton and its Text property to Retrieve Records. Double-click the Button to generate a recordsButton_Click() method and view its code. Cut the Fill() method call from the Form1_Load() method and paste it to the recordsButton_Click() method. Save the project and then execute the program again. This time the grid is empty. When you click the button, the grid fills with data.

![](bbox=[0.203, 0.523, 0.976, 0.902])

Figure 14-37 Ralph's Used Cars data accessed after user clicks a button