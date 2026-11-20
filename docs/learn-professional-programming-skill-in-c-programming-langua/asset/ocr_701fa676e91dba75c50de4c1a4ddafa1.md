# The Initialization Section

This is the fourth section of the OpenGL program. This section is usually used to clear the Window background color, select a specified color for the drawing object, set the current matrix mode, and specifies the coordinates system for the clipping planes. This section of the OpenGL program contains a user-defined function that is called or invoked from the main() function of the program. We can give any user-defined name to this function but normally we give some user-defined names such as Init0, Initialize0, Initialization() etc to show the clear meaning of this section of the program. This section or part of the program is optional because we can also use the contents of this section or part of the program inside in the main() function directly without using the user-defined function of this section but it is a good programming approach to use this section of the program and declare a user-defined function for the initialization and invoke or call it from the main() function of the program. Following is the general declaration of the user-defined function of this section or part of the program:

```
void user-defined_name()
{
.....................

Body of the Function
.....................
}
```

This function normally does not return any value because it is used only for initialization purpose. In this user-defined function we normally used the following built-in functions for initialization:

+   * glClearColor()
+   * glMatrixMode();
+   * glLoadIdentity();
+   * glOrtho();