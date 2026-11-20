+   - 43 These lines use a vertical Box object to create the radio buttons that let the user select the size.
+   - 59 These lines use a vertical Box object to create the radio buttons that let the user select the crust style.
+   - 72 These lines use a vertical Box object to create the check boxes that let the user select toppings.
+   - 84 These lines use a horizontal Box object to hold the OK and Close buttons.

Note: This application doesn't include any event listeners, so the buttons don't do anything other than demonstrate how to use the GridBag layout.

# Using Group Layout

Java 1.6 introduced a new Group layout manager. Group layout is most useful when you use it as part of a visual editor — an integrated development environment (IDE) in which you draw new buttons, text fields, and other components with your mouse. But this layout is also good for plain old code-writing.

The thing to remember about Group layout is that the layout describes an arrangement of components from two directions: left to right and from top to bottom. Imagine an ant crawling along a page. The page contains the five buttons shown in Figure 5-7. As the ant crawls from left to right, the ant sees three things:

+   - A button containing the letter D
+   - A column of three buttons (a group)
+   - A button containing the letter Y

![](bbox=[0.15, 0.71, 0.42, 0.83])

The ant sees these three things one after another, so these items form a sequential group. In the middle of its journey, however, the ant sees the column of three buttons (R, O, and T) at the same time, so this column of three buttons is called a parallel group.