
Otherwise, the `else` clause in line 51 takes over, and the `TurnLightOn` method is called on line 53 to turn the light on.

**Step 6:** Switch your view back to the Designer and double-click the `exitButton` control. In the code editor you will see an empty event handler named `exitButton_Click`. Complete the `exitButton_Click` event handler by typing the code shown in lines 59-60 in Program 6-2.

**Step 7:** Save the project. Then, press <kbd>F5</kbd> on the keyboard, or click the **Start Debugging** button <kbd>▶</kbd> on the toolbar to compile and run the application. When the application runs, click the **Switch Light** button several times to simulate several coin tosses. When you are finished, click the **Exit** button to exit the application.

## Program 6-2 Completed code for Form1 in the Lights application

```
1 using System;
2 using System.Collections.Generic;
3 using System.ComponentModel;
4 using System.Data;
5 using System.Drawing;
6 using System.Linq;
7 using System.Text;
8 using System.Threading.Tasks;
9 using System.Windows.Forms;
10
11 namespace Lights
12 {
13 public partial class Form1 : Form
14 {
15 public Form1()
16 {
17 InitializeComponent();
18 }
19
20 private void TurnLightOn()
21 {
22 // Display the "light on" image.
23 lightOnPictureBox.Visible = true;
24
25 // Hide the "light off" image.
26 lightOffPictureBox.Visible = false;
27
28 // Display the light's state.
29 lightStateLabel.Text = "ON";
30 }
31
32 private void TurnLightOff()
33 {
34 // Display the "light off" image.
35 lightOffPictureBox.Visible = true;
36
37 // Hide the "light on" image.
38 lightOnPictureBox.Visible = false;
39
40 // Display the light's state.
41 lightStateLabel.Text = "OFF";
42 }
43
44 private void switchButton_Click(object sender, EventArgs e)
45 {
46 // Reverse the state of the light.
47 if (lightOnPictureBox.Visible == true)
48 {
49 TurnLightOff();
50 }
51 else
52 {
53 TurnLightOn();
54 }
55 }
56
57 private void exitButton_Click(object sender, EventArgs e)
58 {
59 // Close the form.
60 this.Close();
61 }
62 }
63 }
```

## Top-Down Design

In this section, we have discussed and demonstrated how methods work. You have seen how the program jumps to a method when it is called and returns to the part of the program that called the method when the method ends. It is important that you understand these mechanical aspects of methods.

Just as important as understanding how methods work is understanding how to use methods to modularize a program. Programmers commonly use a technique known as top-down design to break down an algorithm into methods. The process of top-down design is performed in the following manner:

- The overall task that the program is to perform is broken down into a series of subtasks.
- Each subtask is examined to determine whether it can be further broken down into more subtasks. This step is repeated until no more subtasks can be identified.
- Once all of the subtasks have been identified, they are written in code.

This process is called top-down design because the programmer begins by looking at the topmost level of tasks that must be performed and then breaks down those tasks into lowest levels of subtasks.

> NOTE: The top-down design process is sometimes called stepwise refinement.

## Checkpoint

- 6.1 What is the difference between a void method and a value-returning method?
- 6.2 What two parts does a method definition have?
- 6.3 What does the phrase “calling a method” mean?
- 6.4 When a void method is executing, what happens when the end of the method is reached?
- 6.5 Describe the steps involved in the top-down design process.

### 6.3 Passing Arguments to Methods

**CONCEPT:** An argument is any piece of data that is passed into a method when the method is called. A parameter is a variable that receives an argument that is passed into a method.

Sometimes it is useful not only to call a method, but also to send one or more pieces of data into the method. Pieces of data that are sent into a method are known as arguments. The method can use its arguments in calculations or other operations.

You are already familiar with how to use arguments in a method call. For example, look at the following statement:

```
MessageBox.Show("Hello");
```

This statement calls the `MessageBox.Show` method and passes the string `"Hello"` as an argument. Here is another example:

```
number = int.Parse(str);
```

Assume that `number` is an `int` variable and `str` is a string variable. This statement calls the `int.Parse` method, passing the `str` variable as an argument.

If you are writing a method and you want it to receive arguments when it is called, you must equip the method with one or more parameter variables. A **parameter variable**, often simply called a **parameter**, is a special variable that receives an argument when a method is called. Here is an example of a method that has a parameter variable:

```
private void DisplayValue(int value)
{
    MessageBox.Show(value.ToString());
}
```

Notice the `int` variable declaration that appears inside the parentheses `(int value)`. This is the declaration of a parameter variable, which enables the `DisplayValue` method to accept an `int` value as an argument. Here is an example of a call to the `DisplayValue` method, passing 5 as an argument:

```
DisplayValue(5);
```

This statement executes the `DisplayValue` method. The argument that is listed inside the parentheses is assigned to the method's parameter variable, `value`. This is illustrated in Figure 6-10.

#### Figure 6-10 Passing the value 5 to the `DisplayValue` method

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_371_0.png)

Inside the `DisplayValue` method, the variable `value` will contain the value of whatever argument was passed into it. If we pass 5 as the argument, the method will display the value 5 in a message box.

You may also pass the contents of variables and the values of expressions as arguments. For example, the following statements call the DisplayValue method with various arguments passed:

```
DisplayValue(x);
DisplayValue(x * 4);
DisplayValue(int.Parse("700"));
```

The first statement is simple. It passes the value of the variable x as the argument to the DisplayValue method. The second statement is also simple, but it does a little more work: it passes the result of the expression x * 4 as the argument to the DisplayValue method. The third statement does even more work. It passes the value returned from the int.Parse method as the argument to the DisplayValue method. (The int.Parse method is called first, and its return value is passed to the DisplayValue method.)

In the Chap06 folder of this book's Student Sample Programs, you will find a project named Argument Demo that demonstrates this method. Figure 6-11 shows the application's form, and Program 6-3 shows the form's code.

#### Figure 6-11 The Argument Demo application's form

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_372_0.png)

## Program 6-3 Code for the Argument Demo application's Form1 form

```
1 using System;
2 using System.Collections.Generic;
3 using System.ComponentModel;
4 using System.Data;
5 using System.Drawing;
6 using System.Linq;
7 using System.Text;
8 using System.Threading.Tasks;
9 using System.Windows.Forms;
10
11 namespace Argument_Demo
12 {
13 public partial class Form1 : Form
14 {
15 public Form1()
16 {
17 InitializeComponent();
18 }
19
20 private void DisplayValue(int value)
21 {
22 MessageBox.Show(value.ToString());
23 }
24
25 private void demo1Button_Click(object sender, EventArgs e)
26 {
27     // Call DisplayValue passing 5 as an argument.
28     DisplayValue(5);
29 }
30
31 private void demo2Button_Click(object sender, EventArgs e)
32 {
33     // Call DisplayValue passing the expression 3 + 5
34     // as an argument.
35     DisplayValue(3 + 5);
36 }
37
38 private void demo3Button_Click(object sender, EventArgs e)
39 {
40     // Use a loop to call DisplayValue 5 times.
41     for (int count = 0; count < 5; count++)
42     DisplayValue(count);
43 }
44
45 private void exitButton_Click(object sender, EventArgs e)
46 {
47     // Close the form.
48     this.Close();
49 }
50 }
51 }
```

The form has four button controls, and a Click event handler has been written for each one. In addition to the event handlers, the code contains the DisplayValue method, which we discussed earlier, in lines 20–23.

If you run the application and click the Demo 1 button, the demo1Button_Click event handler executes. Notice that in line 28 the DisplayValue method is called, passing 5 as an argument. This causes a message box to appear showing the value 5.

If you click the Demo 2 button, the demo2Button_Click event handler executes. In line 35 the DisplayValue method is called, passing the expression 3 + 5 as an argument. This causes a message box to appear showing the value 8.

If you click the Demo 3 button, the demo3Button_Click event handler executes. In line 41 a for loop executes five times, each time passing the count variable as an argument. This causes a message box to appear five times, showing the values 0 through 4.

> **NOTE:** When calling a method and passing a variable as an argument, simply write the variable name inside the parentheses of the method call. Do *not* write the data type of the argument variable in the method call. For example, the following statement causes an error:
> 
> `DisplayValue(int x); // Error!`
> 
> The method call should appear as follows:
> 
> `DisplayValue(x); // Correct`
