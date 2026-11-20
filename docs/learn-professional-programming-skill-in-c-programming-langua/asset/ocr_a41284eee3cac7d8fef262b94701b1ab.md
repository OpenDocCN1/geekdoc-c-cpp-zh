Drawing Section of the OpenGL program. Following is the general declaration of the glutDisplayFunc() Function:

```
void glutDisplayFunc(void (*Function_name)(void));
```

This function takes one parameter *Function_name that specifies a user-defined function we want to call or invoke using the glutDisplayFunc() function.

# Initialization of GLUT Library

The OpenGL programs are executed when we initialize the GLUT library. The GLUT library is initialized by using a built-in function glutInit() of the GLUT library. This function must be called before any other GLUT functions because it initializes the GLUT library and without initialization of the GLUT library we cannot use any built-in function of the GLUT library. The glutInit() function works same as the initigraph() function of the Borland Graphics Interface (BGI). The glutInit() function takes two parameters. The parameters of the glutInit() function are same as the parameters of the main() function of the program. Following is the general declaration of the glutInit() function:

```
void glutInit(int &argc, char **argv);
```

This function takes two parameters such as argc, and argv. The argc is an integer pointer variable that points to the program unmodified argc variable from the main function and the second parameter argv is the program unmodified argv variable from the main function of the program. The glutInit() function is usually used inside in the main() or driver function of the program. When we run the OpenGL program then the main() or driver function of the program automatically initializes the glutInit() function.

# Initialization of Display Mode

When we initialize the glutInit() function then we initialize the initial display mode for the Window. The display mode is initialized by using a built-in GLUT library function glutInitDisplayMode().