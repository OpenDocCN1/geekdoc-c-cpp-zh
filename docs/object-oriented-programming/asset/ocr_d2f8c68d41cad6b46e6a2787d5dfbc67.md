| Method | Description |
|---|---|
| void setEnabled(boolean b) | Enables a component if the parameter b is set to true; otherwise, the component is disabled. |
| void setBounds(int x, int y, int w, int h) | Sets the component in rectangular bounds. The x and y parameters of the setBounds() method set the x and y coordinates of the rectangle and the w and h parameters set the width and height. |

Next, let's discuss the Container class.

# Exploring the Container Class

A generic AWT container object is a component that contains other AWT components. The components added to a container are tracked in a list. The order of the list defines the front-to-back stacking order of the components within the container. When a component is added to a container and no index is specified in the add() method, to append the component at a specified location, it is added to the end of the list. The Container class is an abstract class that cannot be instantiated and some of its methods must be implemented by its subclass. Table 3 lists noteworthy methods of the Container class:

| Method | Description |
|---|---|
| Component add(Component comp) | Appends a component, passed as an argument, to the end of a container. |
| Component add(Component comp, int index) | Appends a component, passed as an argument, at the specified position in a container. |
| Component getComponent(int x, int y) | Retrieves the component with the x and y coordinates. |
| void remove(int index) | Removes the component, specified by index, from a container. |
| LayoutManager getLayout() | Gets the layout manager for a container. |
| void setFont(Font f) | Sets the font for the text of a container. |
| void setLayout(LayoutManager l) | Sets the layout for a container. |
| void update(Graphics g) | Updates a container. |

Let's discuss the Panel, Window and Frame classes in the following subsections.

# Exploring the Panel Class

The Panel class is a subclass of the Container class and a superclass of the Applet class. A panel serves as a container for attaching other components or panels. You can add a title bar, menu bar, or border to a panel window. When screen output of an applet is displayed inside a browser, the screen output appears on the Panel object provided in the application. Moreover, because of the absence of a title bar, menu bar, or border, you do not see these items when an applet runs in a browser. However, when you run an applet by using an applet viewer, the applet viewer displays the title bar and border. You can add other components,