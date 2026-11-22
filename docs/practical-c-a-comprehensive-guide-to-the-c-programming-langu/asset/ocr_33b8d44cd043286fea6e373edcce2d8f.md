```
glutDisplayFunc(display);
glutReshapeFunc(reshape);
glutMouseFunc(mouse); // Register the mouse callback function
glutMainLoop();

return 0;
}
```

# Example 3: Real-Time Line Drawing

The third example adds a layer of interactivity by allowing users to draw a line in real-time. As the user holds down the mouse button and drags the cursor, a line is drawn from the click point to the current cursor position, updating as the mouse moves.

We accomplish this by introducing a "drawing" flag that tracks whether the user is currently holding down the mouse button. When the mouse button is pressed, the flag is set, and the starting point of the line is defined. As the mouse moves, the end point of the line is continuously updated to the current mouse position, which is achieved by using `glutMotionFunc` to register a callback that is called when the mouse moves.

When the mouse button is released, the "drawing" flag is cleared, indicating that we're done drawing the line. Note that the drawn line doesn't persist on the screen after the mouse button is released. If you want the line to persist, you would need to store each line's start and end points in a data structure, similar to Example 2.

C:

```
#include <GL/glut.h>

int startPoint[2]; // Starting point of the line
int endPoint[2]; // End point of the line
int drawing = 0; // Boolean indicating if we are currently drawing

void display() {
glClear(GL_COLOR_BUFFER_BIT);
```