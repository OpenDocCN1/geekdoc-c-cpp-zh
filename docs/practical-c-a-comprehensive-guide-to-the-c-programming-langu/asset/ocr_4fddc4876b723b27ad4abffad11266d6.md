```
}
```

In this example, we first initialize GLUT with `glutInit`, set the display mode with `glutInitDisplayMode`, set the window size with `glutInitWindowSize`, set the window position with `glutInitWindowPosition`, and create the window with `glutCreateWindow`. We then set the display callback function with `glutDisplayFunc` and enter the GLUT event processing loop with `glutMainLoop`.

# Drawing a Triangle

Now let's draw a triangle. We can do this by specifying the coordinates of the triangle's vertices and using the `glVertex` function to draw the vertices:

C:

```
#include <GL/glut.h>

void display() {
    glClearColor(0.0f, 0.0f, 0.0f, 1.0f); // Set background color to black and opaque
    glClear(GL_COLOR_BUFFER_BIT); // Clear the color buffer

    // Draw a Red 1x1 Square centered at origin
    glBegin(GL_TRIANGLES); // Each set of 3 vertices form a triangle
    glColor3f(1.0f, 0.0f, 0.0f); // Red
    glVertex2f(-0.5f, -0.5f); // x, y
    glVertex2f(0.5f, -0.5f);
    glVertex2f(0.0f, 0.5f);
    glEnd();

    glFlush(); // Render now
}
```