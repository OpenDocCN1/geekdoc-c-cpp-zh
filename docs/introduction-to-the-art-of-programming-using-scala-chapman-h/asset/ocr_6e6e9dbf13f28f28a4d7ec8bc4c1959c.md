```
frame.visible = true
```

Take some time to run through this code and make sure you understand all of the pieces of it. The way it was presented in this section reflects how you might write it. Writing code is a very non-linear process. You can not expect to write a program from top to bottom straight through. You will generally jump from one part of the code to another, hitting on the areas that you need to complete. This code makes extensive use of functions to break things down. Doing this in your own code will help keep things organized and make it easier to understand.

There are a number of different aspects of this code that are less than ideal. There are ways to put the GUI into inconsistent states. It also is not exactly robust when it comes to the reading of files and you can make it crash if you play with it some. Finding these shortcomings and fixing them is left as an exercise for the student.

# 11.7 End of Chapter Material

# 11.7.1 Summary of Concepts

+   - Most of the programs that people interact with these days have Graphical User Interfaces, GUIs.
+   - We can write GUIs in Scala using types from the `scala.swing` package. This package wraps around code in the `javax.swing` package, which itself sits on top of the `java.awt` package. Occasionally we will have to go back to the Java libraries to include certain types of functionality.
+   - The elements of a GUI are called Components. There are a number of different active and passive Components in the `scala.swing` library. You should consult the API to see everything that is available.
+       - To represent windows you can use `Frame`, `Dialog`, or `MainFrame`.
+       - There many different active Components ranging from the simple `Button` to the complex `Table`.
+       - Complex GUIs are built using panel and pane Components. These Components can hold other Components, including other panels and panes. Different panels and panes have different rules on how their contents are placed and sized.
+       - The window types can be a `MenuBar` that holds Menus. These can hold several types including `MenuItem`s and other Menus.
+       - You can make additional information appear when the user hovers over a Component by setting the `tooltip` member to an appropriate `String` value.
+   - User interactivity for GUIs is different from terminal applications which have a single point of input and can block while waiting for information.
+       - The model in `scala.swing` uses publishers and reactors. Any Component that might take input and which would need to notify some other code to occur will be a `Publisher`. Components can be told to `listenTo` or be `deafTo` various Publishers. They then need to have appropriate `reactions` set to deal with what they are listening to.