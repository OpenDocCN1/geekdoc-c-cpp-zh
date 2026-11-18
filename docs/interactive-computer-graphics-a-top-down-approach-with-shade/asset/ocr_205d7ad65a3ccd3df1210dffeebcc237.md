![](bbox=[0.07, 0.12, 0.32, 0.24])

# FIGURE 2.47 Structure of hierarchical menus.

```
void demo_menu(int id)
{
    switch(id)
    {
    case 1:
        exit(0);
        break;

    case 2:
        glutIdleFunc(idle);
        break;

    case 3:
        glutIdleFunc(NULL);
        break;
    }
    glutPostRedisplay();
}
```

The call to glutPostRedisplay requests a redraw through the glutDisplayFunc callback, so that the screen is drawn again without the menu. GLUT also supports hierarchical menus, as shown in Figure 2.47. For example, suppose that we want the main menu that we create to have only two entries. The first entry still causes the program to terminate, but now the second causes a submenu to pop up. The submenu contains the two entries for turning the rotation on and off. The following code for the menu (which is in main) should be clear:

```
sub_menu = glutCreateMenu(rotation_menu);
glutAddMenuEntry("start rotation", 2);
glutAddMenuEntry("stop rotation", 3);
glutCreateMenu(top_menu);
glutAddMenuEntry("Quit", 1);
glutAddSubMenu("start/stop rotation", sub_menu);
glutAttachMenu(GLUT_RIGHT_BUTTON);
```

Writing the callback functions, rotation_menu and top_menu, should be a simple exercise.