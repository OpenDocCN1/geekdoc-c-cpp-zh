
## LISTING 10.16 continued

```
SliderListener listener = new SliderListener();
rSlider.addChangeListener (listener);
gSlider.addChangeListener (listener);
bSlider.addChangeListener (listener);

rLabel = new JLabel ("Red: 0");
rLabel.setAlignmentX (Component.LEFT_ALIGNMENT);
gLabel = new JLabel ("Green: 0");
gLabel.setAlignmentX (Component.LEFT_ALIGNMENT);
bLabel = new JLabel ("Blue: 0");
bLabel.setAlignmentX (Component.LEFT_ALIGNMENT);

controls = new JPanel();
BoxLayout layout = new BoxLayout (controls, BoxLayout.Y_AXIS);
controls.setLayout (layout);
controls.add (rLabel);
controls.add (rSlider);
controls.add (Box.createRigidArea (new Dimension (0, 20)));
controls.add (gLabel);
controls.add (gSlider);
controls.add (Box.createRigidArea (new Dimension (0, 20)));
controls.add (bLabel);
controls.add (bSlider);

colorPanel = new JPanel();
colorPanel.setPreferredSize (new Dimension (100, 100));
colorPanel.setBackground (new Color (0, 0, 0));

add (controls);
add (colorPanel);
}

//****************************************************************
// Represents the listener for all three sliders.
//****************************************************************
private class SliderListener implements ChangeListener
{
private int red, green, blue;
```

## LISTING 10.16 continued

```
// Gets the value of each slider, then updates the labels and
// the color panel.
// ---------------------------------------------------------
public void stateChanged (ChangeEvent event)
{
    red = rSlider.getValue();
    green = gSlider.getValue();
    blue = bSlider.getValue();

    rLabel.setText ("Red: " + red);
    gLabel.setText ("Green: " + green);
    bLabel.setText ("Blue: " + blue);

    colorPanel.setBackground (new Color (red, green, blue));
}
}
```

constructor specifies the slider's initial value. In our example, the initial value of each slider is zero, which puts the slider knob to the far left when the program initially executes.

The panel called colorPanel is used to display the color specified by the sliders by setting its background color. Initially, the settings of the sliders are all zero, which correspond to the initial color displayed (black).

The JSlider class has several methods that allow the programmer to tailor the look of a slider. Major tick marks can be set at specific intervals using the setMajorTickSpacing method. Intermediate minor tick marks can be set using the setMinorTickSpacing method. Neither is displayed, however, unless the setPaintTicks method, with a parameter of true, is invoked as well. Labels indicating the value of the major tick marks are displayed if indicated by a call to the setPaintLabels method.

Note that in this example, the major tick spacing is set to 50. Starting at zero, each increment of 50 is labeled. The last label is therefore 250, even though the slider value can reach 255.

A slider produces a *change event*, indicating that the position of the slider and the value it represents has changed. The `ChangeListener` interface contains a single method called `stateChanged`. In the `SlideColor` program, the same listener object is used for all three sliders. In the `stateChanged` method, which is called whenever any of the sliders is adjusted, the value of each slider is obtained, the labels of all three are updated, and the background color of the display panel is revised. It is actually only necessary to update one of the labels (the one whose corresponding slider changed). However, the effort to determine which slider was adjusted is not warranted. It's easier—and probably more efficient—to update all three labels each time. Another alternative is to have a unique listener for each slider, though that extra coding effort is not needed either.

A slider is often a good choice when a large range of values is possible but strictly bounded on both ends. Compared to alternatives such as a text field, sliders convey more information to the user and eliminate input errors.

## Summary of Key Concepts

- A polymorphic reference can refer to different types of objects over time.
- The binding of a method invocation to its definition is performed at run time for a polymorphic reference.
- A reference variable can refer to any object created from any class related to it by inheritance.
- The type of the object, not the type of the reference, is used to determine which version of a method to invoke.
- An interface name can be used to declare an object reference variable.
- An interface reference can refer to any object of any class that implements that interface.
- A parameter to a method can be polymorphic, giving the method flexible control of its arguments.
- Implementing a sort algorithm polymorphically allows it to sort any comparable set of objects.
- Polymorphism allows us to apply a consistent approach to inconsistent behaviors.
- We should hone our design senses to identify situations that lend themselves to polymorphic solutions.
- Establishing the relationship between a listener and the component it listens to is accomplished using polymorphism.
- A file chooser allows the user to browse a disk and select a file to be processed.
- A color chooser allows the user to select a color from a palette or use RGB values.
- A slider lets the user specify a numeric value within a bounded range.

## Exercises

Visit www.myprogramminglab.com to complete many of these Exercises online and get instant feedback.

![](img/1efaab5d34a978460f04ec9facb45c1a_557_0.png)

- EX 10.1 Draw and annotate a class hierarchy that represents various types of faculty at a university. Show what characteristics would be represented in the various classes of the hierarchy. Explain how polymorphism could play a role in the process of assigning courses to each faculty member.

- EX 10.2 Draw and annotate a class hierarchy that represents various types of animals in a zoo. Show what characteristics would be represented in the various classes of the hierarchy. Explain how polymorphism could play a role in guiding the feeding of the animals.

- EX 10.3 Draw and annotate a class hierarchy that represents various types of sales transactions in a store (cash, credit, etc.). Show what characteristics would be represented in the various classes of the hierarchy. Explain how polymorphism could play a role in the payment process.

- EX 10.4 What would happen if the pay method were not defined as an abstract method in the StaffMember class of the Firm program?

- EX 10.5 Explain how a call to the addMouseListener method represents a polymorphic situation.

- EX 10.6 Draw the containment hierarchy tree for the SlideColor program.

## Programming Projects

Visit www.myprogramminglab.com to complete many of these Programming Projects online and get instant feedback.

![](img/1efaab5d34a978460f04ec9facb45c1a_558_0.png)

- PP 10.1 Modify the Firm example from this chapter such that it accomplishes its polymorphism using an interface called Payable.

- PP 10.2 Modify the Firm example from this chapter such that all employees can be given different vacation options depending on their classification. Modify the driver program to demonstrate this new functionality.

- PP 10.3 Implement the Speaker interface described in Section 10.3, and create three classes that implement Speaker in various ways. Create a driver class whose main method instantiates some of these objects and tests their abilities.

- PP 10.4 Rewrite the Sorting class so that both sorting algorithms put the values in descending order. Create a driver class with a main method to exercise the modifications.

- PP 10.5 Modify the Movies program from Chapter 8 so that it keeps the DVDs sorted by title.

- PP 10.6 Design and implement a program that graphically displays the processing of a selection sort. Use bars of various heights to represent the values being sorted. Display the set of bars after each swap. Put a delay in the processing of the sort to give the human observer a chance to see how the order of the values changes.

- PP 10.7 Repeat PP 10.6 using an insertion sort.

- PP 10.8 Design and implement a program that combines the functionality of the StyleOptions and QuoteOptions programs from Chapter 5. That is, the new program should present the appropriate quote (using radio buttons) whose style can be changed (using checkboxes). Also include a slider that regulates the size of the quotation font. Design the containment hierarchy carefully and use layout managers as appropriate to create a nice interface.

- PP 10.9 Design and implement an application that draws the graph of the equation $ax^2 + bx + c$, where the values of $a$, $b$, and $c$ are set using three sliders.
