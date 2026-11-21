# How to use class diagrams and the Class Details window

Figure 12-18 shows a class diagram that includes two classes in the Product Maintenance application. Here, you can see the members that make up these classes. For instance, the members for the Product class include the private fields named code, description, and price; the Code, Description, and Price properties; the overloaded GetDisplayText method; and the overloaded Product constructor. Here again, the padlocks on the icons for the private fields indicate that these fields are not accessible from outside the class. Also, the dashed line around the Validator class indicates that it’s a static class.

You can create a class diagram like this one by right-clicking on the project name in the Solution Explorer, and selecting the View Class Diagram command from the resulting menu. This creates a class diagram that contains every class in the project. Then, you can remove any class from the diagram by clicking on it and pressing the Delete key. And you can add a new class by dragging it from the Solution Explorer onto the diagram.

Another way to create a class diagram is to right-click on just one class in the Solution Explorer and select the View Class Diagram command. That creates a class diagram with just one class. Then, you can add other classes to the diagram by dragging them from the Solution Explorer.

After you create a class diagram, you can use the Class Designer toolbar to adjust the diagram. For instance, you can click on the a:T button to display both the name and type for each member of a class, and you can click on the a( ) button to display the name, type, and signature for each member.

When you select a class in a class diagram, you can use the Class Details window that’s below the diagram to view the details about the members of the class or the selected member in that class. In this figure, for example, the Code property is selected in the class diagram so it is also highlighted in the Class Details window.

To navigate to the code for any member of the selected class, just double-click the icon for the member in either the class diagram or the Class Details window. Then, Visual Studio will open the class in the Code Editor window (if it isn’t already open) and jump to the code for the selected member.

To generate the starting code for new properties, methods, fields, and events, click on the appropriate row or button in the Class Details window. For example, you can click on the <add property> row or the New Property button in the Class Details window to start a new property. Then, you enter the name, type, and modifier in the row. To jump to the Code Editor so you can complete the code for the property, you can double-click on the icon for the row. Using the Class Details window like this is a quick way to develop the starting code for all of the members of a class.

Finally, to delete a member from a class, you can press the Delete key when the member is selected in either the class diagram or the Class Details window. This not only deletes the member from the class diagram and Class Details window, it also deletes the code for that member in the Code Editor.