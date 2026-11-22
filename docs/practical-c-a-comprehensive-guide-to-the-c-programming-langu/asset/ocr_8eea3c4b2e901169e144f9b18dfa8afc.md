```
glutInitDisplayMode(GLUT_SINGLE | GLUT_RGB);
glutInitWindowSize(500, 500);
glutInitWindowPosition(100, 100);
glutCreateWindow("OpenGL - Drawing a Line with Mouse Clicks");
glutDisplayFunc(display);
glutReshapeFunc(reshape);
glutMouseFunc(mouse); // Register the mouse callback function
glutMainLoop();
return 0;
}
```

# Example 2: Drawing Multiple Lines on Mouse Clicks

The second example extends the first by allowing the user to draw multiple lines. Each pair of mouse clicks defines a new line. The start point of the line is set by the first click, and the end point is defined by the second click. After a pair of clicks, a new line is drawn in addition to the previous lines.

To keep track of all points, we use a dynamic array of `Point` structures, which grow as the user clicks the mouse. After each pair of clicks, `glutPostRedisplay` is called to redraw the screen with all defined lines.

C:

```
#include <GL/glut.h>
#include <stdlib.h>

typedef struct {
 int x, y;
} Point;

Point* points = NULL;
int point_count = 0; // Number of points specified

void display() {
 glClear(GL_COLOR_BUFFER_BIT);
```