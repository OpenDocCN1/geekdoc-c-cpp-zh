
## 4. Nostalgic Songs

You love nostalgic songs, and would like to create a database of such songs. For this you would like to collect the title and singers of your favorite songs.

Take the song: Summer of '69

And the singer of this song: Bryan Adams

Think of your five favorite songs and identify the name of its singer or band. Then, create an application that has a Label and two buttons on a form. One of the buttons should read “Song” and the other button should read “Artist.” When the Song button is clicked, the title of the song is displayed in the Label control. When the Artist button is clicked, the name of the singer is displayed in the Label control.

## 5. Heads or Tails

In the Student Sample Programs that accompany this book you will find a folder named Images\Coins that contains images showing the heads and tails sides of a coin. Create an application with a Show Heads button and a Show Tails button. When the user clicks the Show Heads button, an image of the heads side of a coin should appear. When the user clicks the Show Tails button, an image of the tails side of a coin should appear. Figure 2-81 shows examples of how the application's form might appear.

### Figure 2-81 The Heads or Tails application

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_134_0.png)

## 6. Orion Constellation

Orion is one of the most famous constellations in the night sky. In the Chap02 folder of the Student Sample Programs that accompany this book, you will find an image file named Orion.bmp, which contains a diagram of the Orion constellation. Create an application that displays the Orion image in a PictureBox control, as shown on the left in Figure 2-82. The application should have a button that, when clicked, displays the names of each of the stars, as shown on the right in Figure 2-82. The application should have another button that, when clicked, hides the star names. The names of the stars are Betelgeuse, Meissa, Alnitak, Alnilam, Mintaka, Saiph, and Rigel.

Hint: Place the PictureBox control with the Orion image on the form. Then, place Label controls containing the star names on top of the PictureBox. Use the Properties window to set each of the Label control’s Visible property to False. That will cause the labels to be invisible when the application runs. The Show Star Names button will set each of the Label control’s Visible property to true, and the Hide Star Names button will set each of the Label control’s Visible property to false.

### Figure 2-82 The Orion Constellation application

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_135_0.png)

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_135_1.png)

This page intentionally left blank

## CHAPTER 3 Processing Data

| 3.1 Reading Input with TextBox Controls | 3.7 Simple Exception Handling |
| --- | --- |
| 3.2 A First Look at Variables | 3.8 Using Named Constants |
| 3.3 Numeric Data Types and Variables | 3.9 Declaring Variables as Fields |
| 3.4 Performing Calculations | 3.10 Using the Math Class |
| 3.5 Inputting and Outputting Numeric Values | 3.11 More GUI Details |
| 3.6 Formatting Numbers with the ToString Method | 3.12 Using the Debugger to Locate Logic Errors |

### 3.1 Reading Input with TextBox Controls

CONCEPT: The TextBox control is a rectangular area that can accept keyboard input from the user.

Many of the programs that you will write from this point forward will require the user to enter data. The data entered by the user will then be used in some sort of operation. One of the primary controls that you will use to get data from the user is the TextBox control.

A TextBox control appears as a rectangular area on a form. When the application is running, the user can type text into a TextBox control. The program can then retrieve the text that the user entered and use that text in any necessary operations.

In the Toolbox, the TextBox tool is located in the Common Controls group. When you double-click the tool, a TextBox control is created on the form, as shown in Figure 3-1. When you create TextBox controls, they are automatically given default names such as textBox1, textBox2, and so forth. As you learned in Chapter 2, you should always change a control's default name to something more meaningful.

When the user types into a TextBox control, the text is stored in the control's Text property. In code, if you want to retrieve the data that has been typed into a TextBox, you simply retrieve the contents of the control's Text property.

### Figure 3-1 A TextBox control

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_138_0.png)

> NOTE: When you retrieve the contents of the Text property, you always get a string. Any operation that can be performed on a string can be performed on a control's Text property.

Let's look at an example. Make sure you have downloaded the student sample programs from the book's companion Web site (at www.pearsonglobaleditions.com/Gaddis). In the Chap03 folder, you will find a project named TextBox Demo. Figure 3-2 shows the form, with most of the control names specified, and Figure 3-3 shows the form's code. (In Figure 3-3, to conserve space on the page, we have scrolled past the using directives that appear at the top of the code file.)

Notice in Figure 3-3 that the readInputButton control's Click event handler performs the following assignment statement:

```
outputLabel.Text = nameTextBox.Text;
```

This statement assigns the value of the nameTextBox control's Text property to the outputLabel control's Text property. In other words, it gets any text that has been entered by the user into the nameTextBox control and displays it in the outputLabel control. If you run the application, Figure 3-4 shows an example of how the form appears after you have entered Kathryn Smith and clicked the readInputButton control.

### Figure 3-2 The TextBox Demo application

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_138_1.png)

### Figure 3-3 The form's code (excluding the using directives)

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_139_0.png)

### Figure 3-4 The user's name displayed in the label

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_139_1.png)

### Clearing the Contents of a TextBox Control

You can clear the contents of a TextBox control in the same way that you clear the contents of a Label control: you assign an empty string ("") to the control's Text property. For example, the following statement clears the contents of the nameTextBox control:

```
nameTextBox.Text = "";
```

When this statement executes, the nameTextBox control will appear empty on the application's form.

### Checkpoint

- 3.1 What control can be used to gather text input from the user?
- 3.2 In code, how do you retrieve data that has been typed into a TextBox control?
- 3.3 What type of data does a control's Text property always contain?
- 3.4 How do you clear the contents of a TextBox control?

### 3.2 A First Look at Variables

**CONCEPT:** A variable is a storage location in memory that is represented by a name.

Most programs store data in the computer's memory and perform operations on that data. For example, consider the typical online shopping experience: you browse a Web site and add the items that you want to purchase to the shopping cart. As you add items to the shopping cart, data about those items is stored in memory. Then, when you click the checkout button, a program running on the Web site's computer calculates the cost of all the items you have in your shopping cart, applicable sales taxes, shipping costs, and the total of all these charges. When the program performs these calculations, it stores the results in the computer's memory.

Programs use variables to store data in memory. A **variable** is a storage location in memory that is represented by a name. For example, a program that manages a company's customer mailing list might use a variable named `lastName` to hold a customer's last name, a variable named `firstName` to hold the customer's first name, a variable named `address` to hold the customer's mailing address, and so forth.

In C#, you must declare a variable in a program before you can use it to store data. You do this with a **variable declaration**, which specifies two things about the variable:

- 1. The variable's data type, which is the type of data the variable will hold
- 2. The variable's name

A variable declaration statement is written in this general format:

```
DataType VariableName;
```

Let's take a closer look at each of these.

### Data Type

A variable's **data type** indicates the type of data that the variable will hold. Before you declare a variable, you need to think about the type of value that will be stored in the variable. For example, will the variable hold a string or a number? If it will hold a number, what kind of number will it be, an integer or a real number? When you have determined the kind of data that the variable will hold, you select one of the data types that C# provides for a variable.

The C# language provides many data types for storing fundamental types of data, such as strings, integers, and real numbers. These data types are known as **primitive data types**. We will look at several of them in this chapter.

### Variable Name

A **variable name** identifies a variable in the program code. When naming a variable, you should always choose a meaningful name that indicates what the variable is used for. For example, a variable that holds the temperature might be named `temperature`, and a variable that holds a car's speed might be named `speed`. You may be tempted to give variables short, nondescript names such as `x` or `b2`, but names such as these give no clue as to the purpose of the variable.

In addition, there are some specific rules that you must follow when naming a variable. The same rules for identifiers that apply to control names also apply to variable names. We discussed these rules in Chapter 2, but we review them now:

- The first character must be one of the letters a through z or A through Z or an underscore character ( _ ).
