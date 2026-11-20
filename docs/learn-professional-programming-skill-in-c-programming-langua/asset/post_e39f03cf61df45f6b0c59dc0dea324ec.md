
![](img/0e3637a7676877edf76226450b62eb23_712_0.png)

- 5. When we click the Finish Button of the Application Setting Page then the project is created and name of the project we gave to our project is displayed in the Solution Explorer window. In the Solution Explorer window, right-click on the name of the project and click Add and then click New Item. When we click on the New Item then it opens a dialog box that is called Add New Item dialog box. From the Add New Item dialog box we select the C++ File (.cpp) and in the Name box field we type any name for the file and then click the Add Button. Following is the snapshot of the Add New Item dialog box window:

![](img/0e3637a7676877edf76226450b62eb23_713_0.png)

When we add the C++ (.cpp) file to the Win32 Application project then a blank file is displayed where we place the source code of our Win32 Application.

## The Basic Program Structure of Win32 Application

The program structure is a sequence of the program codes we write for the development of an application using the code editor of a programming language. The basic program structure of the Win32 Application contains the following parts or sections:

- The Header Files declaration Section
- The Function prototypes declaration Section
- The Entry Point of Win32 Applications Section
- The Messages Processing Section

### The Header Files declaration section

The Win32 Application always starts from the header files declaration section like other non-Win32 Applications. The header files declaration is the first section of all C++ programs in which we include the specific header files in our C++ program. Each header file contains some specific built-in functions, macros, type definitions and constant values etc. The Win32 Applications usually use a header file windows.h. Therefore, we must include this header file in this section of the Win32 Application. This section is also used to declare all the global variables we want to use in the Win32 Application.

### The Function prototypes declaration section

This is the second section of a Win32 Application where we declare the prototypes of the user-defined functions we are using in our Win32 Application. Each user-defined function has a prototype that must be defined before the using of that function. A prototype is a declaration of a function that tells the compiler about the function name, the function list of arguments or parameters, and the function returns type.

### The Entry Point of Win32 Applications

This section of the Win32 Application is very important because in this section we declare an entry point of the Win32 Application. Each Win32 application has an entry point that handles and manages the entire program. The entry point of a Win32 Application is usually a procedure or a function that executes the application and provides different resources to all parts of the application. When we run a Win32 application then it always starts execution from the entry point and entry point then executes the entire application or program step by step according to the application or program nature and structure. The C++ programming language provides a built-in main or a driver function for the Win32 Application that is called WinMain function. The WinMain function is a main or a driver function of all the Win32 Applications. Each Win32 Application starts execution from the WinMain() function because it is an entry point of the Win32 Applications. A Win32 Application cannot be executed without the WinMain() function. The WinMain() function of Win32 Applications is similar to the main() function of non-Win32 Applications but the main difference is that a WinMain() function is a special type of main or driver function that takes various arguments or parameters for different tasks and we cannot use it without the parameter list like a main() function.

### The Messages Processing Section

This is usually the last section of a Win32 Application where all the messages are processed. The messages are events that occur in the application by the internal or external sources for example, when we press any key from the keyboard then the keyboard button press event or message occurs similarly, when we press the mouse button then the mouse button press event or message occurs, when we resize the window then the resize event occurs, when a window is loaded into the memory then a load event or message occurs in the application and so on. The Win32 Applications process all the events or messages using a user-defined function that is called Window Procedure. A Window Procedure is a user-defined function that is used to manage and process all the messages sent by the system. The messages and the Window Procedure will be covered later in this chapter in details. Following is the general program structure of a Win32 Application:

```
The Header Files Declaration Section
......................................
......................................

The Function Prototype Declaration Section
......................................
......................................

//The Entry Point or main function of the Win32 Application

Return_Type WinMain ( ...... Parameter_List ...... )
{
......................................

//Body of the Win32 Application
......................................

return 0;
}

The Window Procedure

Return_Type WindowProcedure ( ...... Parameter_List ...... )
{
......
//Body of the Window Procedure
......
return 0;
}
```

### The WinMain Function

A Win32 application starts from a function WinMain(). The WinMain() is a driver function of Win32 applications like a main() function of other C++ programs. The Win32 applications always start from the WinMain() function and it is an entry point for all Win32 applications. The WinMain() function is responsible to initialize a Win32 application, displays the main window of the Win32 application, and starts the message loop. The WinMain() function is also responsible to terminate the message loop when it receives a request from the message queue. The WinMain() function is defined in the windows.h header file. If we want to develop a Win32 application then we must start it from the WinMain() function and must include the windows.h header file in our application. Following is the general declaration of the WinMain() function:

```
int WinMain(HINSTANCE hInstance,
HINSTANCE hPrevInstance,
LPSTR lpCmdLine,
int nCmdShow);
```

The WinMain() function takes four arguments or parameters. These parameters are hInstance, hPrevInstance, lpCmdLine, and nCmdShow. Following is the details of these parameters:

#### hInstance

The hInstance is the first parameter of the WinMain() function. This parameter is a handle to an instance that indicates the current instance of the application.

#### hPrevInstance

The hPrevInstance is the second parameter of the WinMain() function. This parameter is a handle to an instance that indicates the previous instance of the application. If multiple copies of the same application are open then this parameter indicates the last instance of the application. If no multiple copies of the same application are open then this parameter is NULL.

#### lpCmdLine

This parameter of the WinMain() function is a pointer to a null-terminated string that holds the command lines passed to the program. This parameter holds all the command lines passed to the program except the program name. This parameter is similar to the argv parameter of the main() function.

#### nCmdShow

This parameter is an integer value and it is a flag that determines how the application window is to be displayed such as a minimized window, maximized window, normal window, restore window, default window, or hidden window etc. This parameter takes a constant value and displays the application window according to that constant value. There are different types of constant values are defined. Each type of constant value displays a separate type of window for the application. Following is the details of these constant values:

| Constant Value | Description |
| :--- | :--- |
| SW_HIDE | This constant value is used to hide the current application window and activates another window. |
| SW_SHOWNORMAL | This constant value is used to activate and display the application window. If the application window is currently minimized or maximized then this constant value restores it to its original size. |
