+   c) The constant should be either BOTH, HORIZONTAL, VERTICAL or NONE.
+   d) paintComponent should be paintComponent, and the method should call super.paintComponent( g ) as its first statement.
+   e) The JFrame's setSize method must also be called to establish the size of the window.

# Exercises

# 25.4 (Fill-in-the-Blanks) Fill in the blanks in each of the following statements:

+   a) A JMenuItem that is a JMenu is called a(n) __________.
+   b) Method __________ attaches a JMenuBar to a JFrame.
+   c) Container class __________ has a default BoxLayout.
+   d) A(n) __________ manages a set of child windows declared with class JInternalFrame.

# 25.5 (True or False) State whether each of the following is true or false. If false, explain why.

+   a) Menus require a JMenuBar object so they can be attached to a JFrame.
+   b) BoxLayout is the default layout manager for a JFrame.
+   c) JApplets can contain menus.

# 25.6 (Find the Code Errors) Find the error(s) in each of the following. Explain how to correct the error(s).

+   a) x.add( new JMenuItem( "Submenu Color" ) ); // create submenu
+   b) container.setLayout( new GridBagLayout() );

25.7 (Display a Circle and its Attributes) Write a program that displays a circle of random size and calculates and displays the area, radius, diameter and circumference. Use the following equations: diameter = 2 x radius, area = π x radius², circumference = 2 x π x radius. Use the constant Math.PI for π (38). All drawing should be done on a subclass of JPanel, and the results of the calculations should be displayed in a read-only JTextArea.

25.8 (Using a JSlider) Enhance the program in Exercise 25.7 by allowing the user to alter the radius with a JSlider. The program should work for all radii in the range from 100 to 200. As the radius changes, the diameter, area and circumference should be updated and displayed. The initial radius should be 150. Use the equations from Exercise 25.7. All drawing should be done on a subclass of JPanel, and the results of the calculations should be displayed in a read-only JTextArea.

25.9 (Varying weightx and weighty) Explore the effects of varying the weightx and weighty values of the program in Fig. 25.21. What happens when a lot has a nonzero weight but is not allowed to fill the whole area (i.e., the fill value is not BOTH)?

25.10 (Synchronizing a JSlider and a JTextField) Write a program that uses the paintComponent method to draw the current value of a JSlider on a subclass of JPanel. In addition, provide a JTextField where a specific value can be entered. The JTextField should display the current value of the JSlider at all times. Changing the value in the JTextField should also update the JSlider. A JLabel should be used to identify the JTextField. The JSlider methods setValue and getValue should be used. [Note: The setValue method is a public int method that does not return a value and takes one integer argument, the JSlider value, which determines the position of the thumb.]

25.11 (Creating a Color Chooser) Declare a subclass of JPanel named MyColorChooser that provides three JSlider objects and three JTextField objects. Each JSlider represents the values from 0 to 255 for the red, green and blue parts of a color. Use these values as the arguments to the Color constructor to create a new Color object. Display the current value of each JSlider in the corresponding JTextField. When the user changes the value of the JSlider, the JTextField should be changed accordingly. Use your new GUI component as part of an application that displays the current Color value by drawing a filled rectangle.