
- SolidBrush class
- state button
- Style property of class Font
- TabIndex property of class Control
- TabStop property of class Control
- ToolTip class
- ThreeState property of class CheckBox
- UseSystemPasswordChar property of class TextBox
- UpDownAlign property of class NumericUpDown
- Value property of class NumericUpDown
- Visible property of class Control
- widget
- Width property of structure Size
- window gadget
- Windows Form

## Self-Review Exercises

- 14.1 State whether each of the following is true or false. If false, explain why.
  - a) The KeyData property includes data about modifier keys.
  - b) A Form is a container.
  - c) All Forms, components and controls are classes.
  - d) CheckBoxes are used to represent a set of mutually exclusive options.
  - e) A Label displays text that a user running an app can edit.
  - f) Button presses generate events.
  - g) All mouse events use the same event arguments class.
  - h) Visual Studio can register an event and create an empty event handler.
  - i) The NumericUpDown control is used to specify a range of input values.
  - j) A control's tool tip text is set with the ToolTip property of class Control.

- 14.2 Fill in the blanks in each of the following statements:
  - a) The active control is said to have the ______.
  - b) The ______ acts as a(n) ______ for the controls that are added.
  - c) GUIs are ______ driven.
  - d) Every method that handles the same event must have the same ______.
  - e) A(n) ______ TextBox masks user input with a character used repeatedly.
  - f) Class ______ and class ______ help arrange controls on a GUI and provide logical groups for radio buttons.
  - g) Typical mouse events include ______ and ______.
  - h) ______ events are generated when a key on the keyboard is pressed or released.
  - i) The modifier keys are ______, ______ and ______.
  - j) A(n) ______ event or delegate can be used to call multiple methods.

## Answers To Self-Review Exercises

14.1 a) True. b) True. c) True. d) False. RadioButtons are used to represent a set of mutually exclusive options. e) False. A Label's text cannot be edited by the user. f) True. g) False. Some mouse events use EventArgs, others use MouseEventArgs. h) True. i) True. j) False. A control's tool tip text is set using a ToolTip component that must be added to the app.

14.2 a) focus. b) container. c) event. d) signature. e) password. f) GroupBox, Panel. g) mouse clicks, mouse moves. h) key. i) Shift, Ctrl, Alt. j) multicast.

## Exercises

### 14.3 Extend the program in Fig. 14.26 to include a CheckBox for every font-style option. [Hint: Use logical exclusive OR (^) rather than testing for every bit explicitly.]

### 14.4 Create the GUI in Fig. 14.41 (you do not have to provide functionality).

![](img/0bb58a0bf8cd9ce396869b1f2d921360_634_0.png)

### Fig. 14.41 | Calculator GUI.

### 14.5 Create the GUI in Fig. 14.42 (you do not have to provide functionality).

![](img/0bb58a0bf8cd9ce396869b1f2d921360_634_1.png)

### Fig. 14.42 | Printer GUI.

### 14.6 (Length Conversion) Write a length conversion program that converts from meter to feet, inches, and centimeters. The length in meters should be entered from the keyboard (via a TextBox). Three more TextBoxes should be used to display the lengths in feet, inches, and centimeters. Use the following formulae for the conversions: 1 Meter = 3.28084 Feet = 39.37 Inches = 100 Centimeters.

### 14.7 (Enhanced Painter) Extend the program of Fig. 14.38 to include options for changing the color and width of the lines drawn. Create a GUI similar to Fig. 14.43. The user should be able to draw on the app’s Panel. To retrieve a Graphics object for drawing, call method panelName.CreateGraphics(), substituting the name of your Panel.

![](img/0bb58a0bf8cd9ce396869b1f2d921360_634_2.png)

### Fig. 14.43 | Drawing Panel GUI.

### 14.8 (Guess the Number Game) Write a program that plays “guess the number” as follows: Your program chooses the number to be guessed by selecting an int at random in the range 1–1000. The program then displays the following text in a label:

> I have a number between 1 and 1000--can you guess my number?
> Please enter your first guess.

A TextBox should be used to input guesses. As each guess is input, the background color should change to red or blue. Red indicates that the user is getting “warmer,” blue that the user is getting “colder.” A Label should display either “Too High” or “Too Low” to help the user zero in on the correct answer. When the user guesses the correct answer, display “Correct!” in a message box, change the form’s background color to green and disable the TextBox. Recall that a TextBox (like other controls) can be disabled by setting the control’s Enabled property to false. Provide a Button that allows the user to play the game again. When the Button is clicked, generate a new random number.

### 14.9 (Stationery Hub) Write an app that allows users to process bills for stationery. The app should calculate the price after deducting applicable discounts and then adding the price of each purchased item, along with any taxes. TextBoxes for inputting the invoice number, order number, the customer name and the office address are provided. Initially, these fields contain text that describes their purpose. Provide CheckBoxes for selecting the item and TextBoxes for inputting the quantities of items to purchase. The app should update the subtotal, total (after deducting discount), tax and amount due when the user changes any one of the quantity fields’ values. The app should also contain a Button that when clicked, returns all fields to their original values. Use 5% for the discount if subtotal exceeds $500. Tax is calculated as 15% of the total. All fields must be filled out, and an item must be checked for the user to enter a quantity for that item.

## Making-a-Difference Exercises

### 14.10 (Ecofont) Ecofont—developed by SPRANQ (a Netherlands-based company)—is a font designed to reduce by as much as 20% the amount of ink used for printing, thus reducing also the number of ink cartridges used and the environmental impact of the manufacturing and shipping processes (using less energy, less fuel for shipping, and so on). The font, based on sans-serif Verdana, has small circular “holes” in the letters that are not visible in smaller sizes—such as the 9- or 10-point type frequently used. Download the free version of Ecofont http://www.ecofont.com/en/products/green_font/download-the-ink-saving-font.html then install the font file ecofont_vera_sans_regular.ttf using the instructions from the Ecofont website. Next, develop a GUI-based program that allows you to type text in a TextBox to be displayed in the Ecofont. Create Increase Font Size and Decrease Font Size buttons that allow you to scale up or down by one point at a time. Set the TextBox’s Font property to 9 point Ecofont. Set the TextBox’s Multiline property to true so the user can enter multiple lines of text. As you scale up the font, you’ll be able to see the holes in the letters more clearly. As you scale down, the holes will be less apparent. To change the TextBox’s font programmatically, use a statement of the form:

```
inputTextBox.Font = new Font(inputTextBox.Font.FontFamily,
inputTextBox.Font.SizePoints + 1);
```

This changes the TextBox’s Font property to a new Font object that uses the TextBox’s current font, but adds 1 to its SizeInPoints property to increase the font size. A similar statement can be used to decrease the font size. What is the smallest font size at which you begin to notice the holes?

### 14.11 (Project: Typing Tutor—Typing a Crucial Skill in the Computer Age) Typing quickly and correctly as an essential skill for working effectively with computers and the Internet. In this exercise, you’ll build an app that can help users learn to “touch type” (i.e., type correctly without looking at the keyboard). The app should display a virtual keyboard that mimics the one on your computer and
