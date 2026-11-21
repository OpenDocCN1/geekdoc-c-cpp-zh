
item in a menu strip, you might initiate an action. More frequently, you see a list box that contains more specific options. Each of these might initiate an action or lead to another menu. You can add a MenuStrip Control object to any Form you create.

- If you examine the Visual Studio IDE or search through the Visual Studio documentation, you will find many other Controls you can use. If you click Project on the main menu and click Add New Item, you can add extra Forms, Files, Controls, and other elements to a project.

## Key Terms

Widgets are interactive controls such as labels, scroll bars, check boxes, and radio buttons.

The Control class provides the definitions for GUI objects.

The Component class provides containment and cleanup for other objects.

In Visual Studio, a method node is a small box that appears to the left of code; you use it to expand or collapse code.

The Font class is used to change the appearance of printed text on Forms.

The logical OR operator is the pipe (|).

A LinkLabel is similar to a Label, but it provides the additional capability to link the user to other sources, such as Web pages or files.

The default event for a Control is the one generated when you double-click the Control while designing it in the IDE. The default event is the method you are most likely to alter when you use the Control, as well as the event that users most likely expect to generate when they encounter the Control in a working application.

The Color class contains a wide variety of predefined colors to use with Controls.

CheckBox objects are GUI widgets the user can click to select or deselect an option. When a Form contains multiple CheckBoxes, any number of them can be checked or unchecked at the same time.

RadioButtons are similar to CheckBoxes, except that when they are placed on a Form, only one RadioButton can be selected at a time—selecting any RadioButton automatically deselects the others.

A PictureBox is a Control in which you can display graphics from a bitmap, icon, JPEG, GIF, or other image file type.

The ListBox Control enables you to display a list of items that the user can select by clicking.

A **ComboBox** is similar to a **ListBox**, except that it displays an additional editing field that allows a user to select from the list or enter new text.

A **CheckedListBox** is also similar to a **ListBox**, with check boxes appearing to the left of each desired item.

The **MonthCalendar** and **DateTimePicker Controls** allow you to retrieve date and time information.

**Snap lines** appear in a design environment to help you align new **Controls** with others already in place.

The **Anchor property** for a **Control** causes it to remain at a fixed distance from the side of a container when the user resizes it.

The **Dock property** for a **Control** attaches it to the side of a container so that the **Control** stretches when the container's size is adjusted.

The **Padding property** of a **Control** specifies the distance between a docked **Control** and the edges of its container.

The **MinimumSize property** and **MaximumSize property** of a **Control** define the limits of the sizes to which users can adjust the **Control**. Each property has two values: **Width** and **Height**.

A **GroupBox** or **Panel** can be used to group related **Controls** on a **Form**.

A **menu strip** is a horizontal list of general options that appears under the title bar of a **Form** or **Window**.

A **MenuStrip Control** is an object on a **Form** that contains a menu strip.

A **modal window** is a secondary window that takes control from a primary window. A user must deal with a modal window before proceeding.

## Review Questions

- 1. Labels, Buttons, and CheckBoxes are all _______.
  - a. GUI objects
  - b. Controls
  - c. widgets
  - d. all of these

- 2. All Control objects descend from _______.
  - a. Form
  - b. Component
  - c. ButtonBase
  - d. all of these

- 3. Which of the following is most like a RadioButton?
  - a. ListControl
  - b. CheckedListBox
  - c. PictureBox
  - d. Button

- 4. Which of the following is not a commonly used Control property?
  - a. BackColor
  - b. Language
  - c. Location
  - d. Size

- 5. The Control you frequently use to provide descriptive text for another Control object is a _______.
  - a. Form
  - b. Label
  - c. CheckBox
  - d. MessageBox

- 6. Which of the following creates a Label named firstLabel?
  - a. firstLabel = new firstLabel();
  - b. Label = new firstLabel();
  - c. Label firstLabel = new Label();
  - d. Label firstLabel = Label();

- 7. The property that determines what the user reads on a Label is the _______ property.
  - a. Text
  - b. Label
  - c. Phrase
  - d. Setting

- 8. Which of the following correctly creates a Font?
  - a. Font myFont = new Font("Arial", 14F, FontStyle.Bold);
  - b. Font myFont = new Font("Courier", 13.6);
  - c. myFont = new Font("TimesRoman", FontStyle.Italic);
  - d. Font myFont = new Font(20, "Helvetica", FontStyle.Underlined);

- 9. The default event for a Control is the one that ________.
  - a. occurs automatically whether a user manipulates the Control or not
  - b. is generated when you double-click the Control while designing it in the IDE
  - c. requires no parameters
  - d. occurs when a user clicks the Control with a mouse

- 10. Assume you have created a Label named myLabel. Which of the following sets myLabel's background color to green?
  - a. myLabel = BackColor.System.Drawing.Color.Green;
  - b. myLabel.BackColor = System.Drawing.Color.Green;
  - c. myLabel.Green = System.Drawing.Color;
  - d. myLabel.Background = new Color.Green;

- 11. A difference between CheckBox and RadioButton objects is ________.
  - a. RadioButtons descend from ButtonBase; CheckBoxes do not
  - b. only one RadioButton can be selected at a time
  - c. only one CheckBox can appear on a Form at a time
  - d. RadioButtons cannot be placed in a GroupBox; CheckBoxes can

- 12. The Checked property of a RadioButton can hold the values ________.
  - a. true and false
  - b. Checked and Unchecked
  - c. 0 and 1
  - d. Yes, No, and Undetermined

- 13. The Control in which you can display a bitmap or JPEG image is a(n) ____________.
  - a. DisplayModule
  - b. ImageHolder
  - c. BitmapControl
  - d. PictureBox

- 14. ListBox, ComboBox, and CheckedListBox objects descend from the same family: ____________.
  - a. ListControl
  - b. List
  - c. ButtonBase
  - d. ListBase

- 15. Which of the following properties is associated with a ListBox but not a Button?
  - a. BackColor
  - b. SelectedItem
  - c. Location
  - d. IsSelected

- 16. With a ListBox you can allow the user to choose ____________.
  - a. only a single option
  - b. multiple selections
  - c. either of these
  - d. none of these

- 17. You can add items to a ListBox by using the ____________ method.
  - a. AddList()
  - b. Append()
  - c. List()
  - d. AddRange()

- 18. A ListBox's SelectedItem property contains __________.
  - a. the position of the currently selected item
  - b. the value of the currently selected item
  - c. a Boolean value indicating whether an item is currently selected
  - d. a count of the number of currently selected items

- 19. When you create a ListBox, by default its SelectionMode is __________.
  - a. Simple
  - b. MultiExtended
  - c. One
  - d. false

- 20. A horizontal list of general options that appears under the title bar of a Form or Window is a __________.
  - a. task bar
  - b. subtitle bar
  - c. menu strip
  - d. list box

## Exercises

- 1. Create a Form that contains two Buttons, one labeled Stop and one labeled Go. Add a Label telling the user to click a button. When the user clicks Stop, change the BackColor of the Form to Red; when the user clicks Go, change the BackColor of the Form to Green. Save the project as StopGo.

- 2. Create a Form that contains at least five Button objects, each labeled with a color. When the user clicks a Button, change the BackColor of the Form appropriately. Save the project as FiveColors.

- 3. Create a Form that contains at least five RadioButton objects, each labeled with a color. When the user clicks a RadioButton, change the BackColor of the Form appropriately. Save the project as FiveColors2.
