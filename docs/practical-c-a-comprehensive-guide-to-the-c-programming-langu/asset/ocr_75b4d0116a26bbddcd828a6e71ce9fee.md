# 3.12.2 CREATING SIMPLE ANIMATIONS WITH OPENGL

Animation is a powerful tool that can bring your applications to life. In this chapter, we will explore how to create simple animations using the OpenGL library in C.

# Creating a Window

As in the previous chapter, we first need to create a window where we can draw our animation. We can use the GLUT library for this purpose:

```
C:

#include <GL/glut.h>

void display() {
    // This function will be filled in later
}

int main(int argc, char** argv) {
    glutInit(&argc, argv);
    glutInitDisplayMode(GLUT_DOUBLE | GLUT_RGB);
    glutInitWindowSize(500, 500);
    glutInitWindowPosition(100, 100);
    glutCreateWindow("OpenGL - Creating a window");
    glutDisplayFunc(display);
    glutMainLoop();
    return 0;
}
```