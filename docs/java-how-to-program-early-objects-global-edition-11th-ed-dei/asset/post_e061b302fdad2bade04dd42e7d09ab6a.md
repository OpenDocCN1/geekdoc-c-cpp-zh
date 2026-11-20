
access only the final or effectively final (Java SE 8) local variables declared in the enclosing method's body.

## Self-Review Exercises

- 12.1 Fill in the blanks in each of the following statements:
    - a) A(n) _____ can display text and accept text input from the user.
    - b) Use a(n) _____ to arrange GUI components into cells in a rectangular grid.
    - c) JavaFX Scene Builder Document window's _____ section shows the structure of the GUI and allows you to select and reorganize controls.
    - d) You implement interface _____ to respond to events when the user moves a Slider's thumb.
    - e) A(n) _____ represents the app's window.
    - f) The method _____ is called by the FXMLLoader before the GUI is displayed.
    - g) The contents of a scene are placed in its _____.
    - h) The elements in the scene graph are called _____.
    - i) _____ allows you to build JavaFX GUIs using drag-and-drop techniques.
    - j) A(n) _____ file contains the description of a JavaFX GUI.

- 12.2 State whether each of the following is true or false. If false, explain why.
    - a) You must create JavaFX GUIs by hand coding them in Java.
    - b) The layout VBox arranges components vertically in a scene.
    - c) To right align controls in a GridPane column, set its Alignment property to RIGHT.
    - d) The FXMLLoader initializes the controller's @FXML instance variables.
    - e) You override class Application's launch method to display a JavaFX app's stage.
    - f) The control that the user is interacting with "has the focus."
    - g) By default, a Slider allows you to select values from 0 to 255.
    - h) A node can span multiple columns in a GridPane.
    - i) Every concrete Application subclass must directly or indirectly override method start.

## Answers to Self-Review Exercises

- 12.1 a) TextField, b) GridPane, c) Hierarchy, d) ChangeListener<Number>, e) Stage, f) initialize, g) scene graph, h) nodes, i) JavaFX Scene Builder, j) FXML.

- 12.2 a) False. You can use JavaFX Scene Builder to create JavaFX GUIs without writing any code. b) True. c) False. The name of the property is HAlignment. d) True. e) True. You override class Application's start method to display a JavaFX app's stage. f) True. g) False. By default a Slider allows you to select values from 0.0 to 100.0. h) True. i) True. j) True.

## Exercises

- 12.3 (Running the Welcome App) In Section 12.4, you built the Welcome app's GUI and previewed it using Scene Builder's Show Preview in Window option. Create an Application subclass—like the one shown in Section 12.5-4—to load and display Welcome.fxml in a JavaFX window.

- 12.4 (Addition App) Create a JavaFX version of the addition program in Fig. 2.7. Use two TextFields to receive the user's input and a Button to initiate the calculation. Display the results in a Label. Since TextField method getText returns a String, you must convert the String the user enters to an int for use in calculations. Recall that the static method parseInt of class Integer takes a String argument representing an integer and returns the value as an int.

- 12.5 (Scrapbooking App) Find four images of famous landmarks using websites such as Flickr. Create an app similar to the Welcome app in which you arrange the images in a collage. Add text that identifies each landmark. You can use images that are part of your project or you can specify the URL of an image that's online.

- 12.6 (Enhanced Tip Calculator App) Modify the Tip Calculator app to allow the user to enter the number of people in the party. Calculate and display the amount owed by each person if the bill were to be split evenly among the party members.

- 12.7 (Mortgage Calculator App) Create a mortgage calculator app that allows the user to enter a purchase price, down-payment amount and an interest rate. Based on these values, the app should calculate the loan amount (purchase price minus down payment) and display the monthly payment for 10-, 20- and 30-year loans. Allow the user to select a custom loan duration (in years) by using a Slider and display the monthly payment for that custom loan duration.

- 12.8 (College Loan Payment Calculator App) A bank offers college loans that can be repaid in 5, 10, 15, 20, 25 or 30 years. Write an app that allows the user to enter the amount of the loan and the annual interest rate. Based on these values, the app should display the loan lengths in years and their corresponding monthly payments.

- 12.9 (Car Payment Calculator App) Typically, banks offer car loans for periods ranging from two to five years (24 to 60 months). Borrowers repay the loans in monthly installments. The amount of each monthly payment is based on the length of the loan, the amount borrowed and the interest rate. Create an app that allows the customer to enter the price of a car, the down-payment amount and the loan's annual interest rate. The app should display the loan's duration in months and the monthly payments for two-, three-, four- and five-year loans. The variety of options allows the user to easily compare repayment plans and choose the most appropriate.

- 12.10 (Miles-Per-Gallon Calculator App) Drivers often want to know the miles per gallon their cars so that they can estimate gasoline costs. Develop an app that allows the user to input the number of miles driven and the number of gallons used and calculates and displays the corresponding miles per gallon.

## Making a Difference

- 12.11 (Body Mass Index Calculator App) The formulas for calculating the BMI are

```
BMI = weightInPounds x 703 / heightInInches x heightInInches
```

or

```
BMI = weightInKilograms / heightInMeters x heightInMeters
```

Create a BMI calculator app that allows users to enter their weight and height and whether they are entering these values in English or metric units, then calculates and displays the user's body mass index. The app should also display the following information from the Department of Health and Human Services/National Institutes of Health so that users can evaluate their BMIs:
    - BMI VALUES
    - Underweight: less than 18.5
    - Normal: between 18.5 and 24.9
    - Overweight: between 25 and 29.9
    - Obese: 30 or greater

- 12.12 (Target-Heart-Rate Calculator App) While exercising, you can use a heart-rate monitor to see that your heart rate stays within a safe range suggested by your trainers and doctors. According to the American Heart Association (AHA), the formula for calculating your maximum heart rate in beats per minute is 220 minus your age in years (http://bit.ly/1AHYtargetHeartRates). Your target heart rate is a range that is 50–85% of your maximum heart rate. [Note: These formulas are estimates provided by the AHA. Maximum and target heart rates may vary based on the health, fitness and gender of the individual. Always consult a physician or qualified health care professional before beginning or modifying an exercise program.] Write an app that inputs the person’s age, then calculates and displays the person’s maximum heart rate and target-heart-rate range.

![](img/4280821619cd5e3c795c4b5e26f298e0_575_0.png)

## Objectives

In this chapter you'll:

- Learn more details of laying out nodes in a scene graph with JavaFX layout panels.
- Continue building JavaFX GUIs with Scene Builder.
- Create and manipulate RadioButtons and ListViews.
- Use BorderPanes and TitledPanes to layout controls.
- Handle mouse events.
- Use property binding and property listeners to perform tasks when a control's property value changes.
- Programmatically create layouts and controls.
- Customize a ListView's cells with a custom cell factory.
- See an overview of other JavaFX capabilities.
- Be introduced to the JavaFX 9 updates in Java SE 9.

| 13.1 Introduction | 13.5 Cover Viewer App: Data-Driven GUIs with JavaFX Collections |
| :--- | :--- |
| 13.2 Laying Out Nodes in a Scene Graph | 13.5.1 Technologies Overview |
| 13.3 Painter App: RadioButtons, Mouse Events and Shapes | 13.5.2 Adding Images to the App's folder |
| 13.3.1 Technologies Overview | 13.5.3 Building the GUI |
| 13.3.2 Creating the Painter.fxml File | 13.5.4 CoverViewer Subclass of Application |
| 13.3.3 Building the GUI | 13.5.5 CoverViewerController Class |
| 13.3.4 Painter Subclass of Application | 13.6 Cover Viewer App: Customizing ListView Cells |
| 13.3.5 PainterController Class | 13.6.1 Technologies Overview |
| 13.4 Color Chooser App: Property Bindings and Property Listeners | 13.6.2 Copying the CoverViewer App |
| 13.4.1 Technologies Overview | 13.6.3 ImageViewCell Custom Cell Class |
| 13.4.2 Building the GUI | 13.6.4 CoverViewerController Class |
| 13.4.3 ColorChooser Subclass of Application | 13.7 Additional JavaFX Capabilities |
| 13.4.4 ColorChooserController Class | 13.8 JavaFX 9: Java SE 9 JavaFX Updates |
| | 13.9 Wrap-Up |

Summary | Self-Review Exercises | Answers to Self-Review Exercises | Exercises

## 13.1 Introduction

This chapter continues our JavaFX presentation that began in Chapter 12. In this chapter, you'll:

- Use additional layouts (TitledPane, BorderPane and Pane) and controls (RadioButton and ListView).
- Handle mouse and RadioButton events.
- Set up event handlers that respond to property changes on controls (such as the value of a Slider).
- Display Rectangles and Circles as nodes in the scene graph.
- Bind a collection of objects to a ListView that displays the collection's contents.
- Customize the appearance of a ListView's cells.

Finally, we overview other JavaFX capabilities and mention Java SE 9's JavaFX changes that are discussed in our online Java SE 9 chapters.

## 13.2 Laying Out Nodes in a Scene Graph

A layout determines the size and positioning of nodes in the scene graph.

### Node Size

In general, a node's size should not be defined explicitly. Doing so often creates a design that looks pleasing when it first loads, but deteriorates when the app is resized or the con-
