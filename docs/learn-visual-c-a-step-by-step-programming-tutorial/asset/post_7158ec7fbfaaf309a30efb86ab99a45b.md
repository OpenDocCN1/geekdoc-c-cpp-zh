
## Example 4-3

### Flight Planner

- Start a new project. In this example, you select a destination city, a seat location, and a meal preference for airline passengers.

- Place a list box, two combo boxes, three labels and two buttons on the form. The form should appear similar to this:

![](img/da3db8c23c9184c7b36b2733f0aad18a_414_0.png)

- Set the form and object properties:

```
Form1:
Name frmPlanner
FormBorderStyle FixedSingle
StartPosition CenterScreen
Text Flight Planner
```

```
listBox1:
Name lstCities
Sorted True
```

```
comboBox1:
Name cboSeat
DropDownStyle DropDownList
```

```
comboBox2:
Name cboMeal
DropDownStyle Simple
Text [Blank]
```

(You may need to resize this control after setting properties).

label1: Text Destination City
label2: Text Seat Location
label3: Text Meal Preference
button1:
Name btnAssign
Text &Assign
button2:
Name btnExit
Text E&xit

Now, the form should look like this:

![](img/da3db8c23c9184c7b36b2733f0aad18a_415_0.png)

- Use this code in the frmPlanner_Load method:

```
private void frmFlight_Load(object sender, EventArgs e) {
    // Add city names to list box
    lstCities.Items.Clear();
    lstCities.Items.Add("San Diego");
    lstCities.Items.Add("Los Angeles");
    lstCities.Items.Add("Orange County");
    lstCities.Items.Add("Ontario");
    lstCities.Items.Add("Bakersfield");
    lstCities.Items.Add("Oakland");
    lstCities.Items.Add("Sacramento");
    lstCities.Items.Add("San Jose");
    lstCities.Items.Add("San Francisco");
    lstCities.Items.Add("Eureka");
    lstCities.Items.Add("Eugene");
    lstCities.Items.Add("Portland");
    lstCities.Items.Add("Spokane");
    lstCities.Items.Add("Seattle");
    lstCities.SelectedIndex = 0;
    // Add seat types to first combo box
    cboSeat.Items.Add("Aisle");
    cboSeat.Items.Add("Middle");
    cboSeat.Items.Add("Window");
    cboSeat.SelectedIndex = 0;
    // Add meal types to second combo box
    cboMeal.Items.Add("Chicken");
    cboMeal.Items.Add("Mystery Meat");
    cboMeal.Items.Add("Kosher");
    cboMeal.Items.Add("Vegetarian");
    cboMeal.Items.Add("Fruit Plate");
    cboMeal.Text = "No Preference";
}
```

This code simply initializes the list box and the list box portions of the two combo boxes.

- Use this code in the btnAssign_Click event:

```
private void btnAssign_Click(object sender, EventArgs e) {
    // Build message box that gives your assignment string message;
    string message;
    message = "Destination: " + lstCities.Text + "\r\n";
    message += "Seat Location: " + cboSeat.Text + "\r\n";
    message += "Meal: " + cboMeal.Text + "\r\n";
    MessageBox.Show(message, "Your Assignment", MessageBoxButtons.OK,
        MessageBoxIcon.Information);
}
```

When the Assign button is clicked, this code forms a message box message by concatenating the selected city (from the list box lstCities), seat choice (from cboSeat), and the meal preference (from cboMeal).

- Use this code in the btnExit_Click event:

```
private void btnExit_Click(object sender, EventArgs e) {
    this.Close();
}
```

- Run the application. Here's my screen with choices I made:

![](img/da3db8c23c9184c7b36b2733f0aad18a_417_0.png)

![](img/da3db8c23c9184c7b36b2733f0aad18a_417_1.png)

And, after clicking **Assign**, I see:

Save the project (saved in **Example 4-3** folder in **LearnVCS/VCS Code\\Class 4** folder).

## Class Review

After completing this class, you should understand:

- How to use the MessageBox dialog assigning messages, icons and buttons
- Useful properties, events, and methods for the form, button, text box, label, check box, and radio button controls
- Where the above listed controls can and should be used
- How GroupBox and Panel controls are used to group controls, particularly radio buttons
- How several events can be handled by a single event method
- The concept of ‘control arrays’ and how to use them
- How to use list box and combo box controls

## Practice Problems 4

Problem 4-1. Message Box Problem. Build an application that lets you see what various message boxes look like. Allow selection of icon, buttons displayed, default button, and input message. Provide feedback on button clicked on displayed message box.

Problem 4-2. Tray Problem. Here's a sheet of cardboard (L units long and W units wide). A square cut X units long is made in each corner:

![](img/da3db8c23c9184c7b36b2733f0aad18a_423_0.png)

If you cut out the four shaded corners and fold the resulting sides up along the dotted lines, a tray is formed. Build an application that lets a user input the length (L) and width (W). Have the application decide what value X should be such that the tray has the largest volume possible. Use the NumericTextBox class developed in Chapter 3 for input.

Problem 4-3. List Box Problem. Build an application with two list boxes. Select items from one box. Click a button to move selected items to the other list box. If you then double-click an item in the second list box, have it return to the first box.

Problem 4-4. Combo Box Problem. Build an application with a Simple style combo box. Populate with some kind of information. If the user decides to type in their own selection (that is, they don't choose one of the listed items), add that new item to the list box portion of the combo box.

## Exercise 4

### Customer Database Input Screen

A new sports store wants you to develop an input screen for its customer database. The required input information is:

- 1. Name
- 2. Age
- 3. City of Residence
- 4. Sex (Male or Female)
- 5. Activities (Running, Walking, Biking, Swimming, Skiing and/or In-Line Skating)
- 6. Athletic Level (Extreme, Advanced, Intermediate, or Beginner)

Set up the screen so that only the Name and Age (use text boxes) and, perhaps, City (use a combo box) need to be typed; all other inputs should be set with check boxes and radio buttons. When a screen of information is complete, display the summarized profile in a message box. Use object-oriented programming to describe the customer. This profile message box should resemble this:

![](img/da3db8c23c9184c7b36b2733f0aad18a_426_0.png)

## 5. More Exploration of the Visual C# Toolbox

## Review and Preview

In this class, we continue looking at tools in the Visual C# toolbox. We will look at some input tools, scroll bars, picture boxes and controls that allow direct interaction with drives, directories, and files.

In the examples, you should start trying to do as much of the building and programming of the applications you can with minimal reference to the notes. This will help you build your programming skills.

## Control Z Order

As you build Windows applications using Visual C#, you will notice that whenever controls occupy the same space on a form, one control is on top of the other. The relative location of controls on a form is established by what is called the Z Order.

As each control is placed on the form, it is assigned a Z Order value. Controls placed last will lie over controls placed earlier. While designing an application, the Z Order can be changed by right-clicking the control of interest. A menu will appear. Selecting BringToFront will bring that control ‘in front’ of all other controls. Conversely, selecting SendToBack will send that control ‘behind’ all other controls.

A control’s Z Order can also be changed in code. Why would you want to do this? Perhaps, you have two controls on the form in exactly the same location, one that should be accessible for one particular operation and the other accessible for another operation. To place one control in front of the other, you need to change the Z Order. The BringToFront and SendToBack methods accomplish this task. For a control named controlExample, the code to accomplish this is: controlExample.BringToFront();

Or

```
controlName.SendToBack();
```

Now, let’s continue our look at the Visual C# toolbox, looking first at more controls that allow ‘point and click’ selections.
