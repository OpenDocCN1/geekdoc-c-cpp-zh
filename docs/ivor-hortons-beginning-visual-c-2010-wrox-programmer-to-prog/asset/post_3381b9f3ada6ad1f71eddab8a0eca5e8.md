
## Event-Driven Programs

You have already seen, in Chapter 1, that a Windows program is event-driven, so a Windows program essentially waits around for something to happen. A significant part of the code required for a Windows application is dedicated to processing events that are caused by external actions of the user, but activities that are not directly associated with your application can nonetheless require that bits of your program code are executed. For example, if the user drags the window of another application that is active alongside your program, this action uncovers part of the client area of the window devoted to your application, your application may need to redraw that part of the window.

## Windows Messages

Events in a Windows application are occurrences such as the user clicking the mouse or pressing a key, or a timer reaching zero. The Windows operating system records each event in a message and places the message in a message queue for the program for which the message is intended. Thus a Windows message is simply a record of the data relating to an event, and the message queue for an application is just a sequence of such messages waiting to be processed by the application. By sending a message, Windows can tell your program that something needs to be done, or that some information has become available, or that an event such as a mouse click has occurred. If your program is properly organized, it will respond in the appropriate way to the message. There are many different kinds of messages, and they can occur very frequently — many times per second when the mouse is being dragged, for example.

A Windows program must contain a function specifically for handling these messages. The function is often called `WndProc()` or `WindowProc()`, although it doesn't have to have a particular name because Windows accesses the function through a pointer to a function that you supply. So the sending of a message to your program boils down to Windows calling a function that you provide, typically called `WindowProc()`, and passing any necessary data to your program by means of arguments to this function. Within your `WindowProc()` function, it is up to you to work out what the message is from the data supplied and what to do about it.

Fortunately, you don't need to write code to process every message. You can filter out those that are of interest in your program, deal with those in whatever way you want, and pass the rest back to Windows. You pass a message back to Windows by calling a standard function provided by Windows called `DefWindowProc()`, which provides default message processing.

## The Windows API

All of the communications between any Windows application and Windows itself use the Windows application programming interface, otherwise known as the Windows API. This consists of literally hundreds of functions that are provided as a standard with the Windows operating system that provides the means by which an application communicates with Windows, and vice versa. The Windows API was developed in the days when C was the primary language in use, long before the advent of C++, and for this reason, structures rather than classes are frequently used for passing some kinds of data between Windows and your application program.

The Windows API covers all aspects of the communications between Windows and your application. Because there is such a large number of functions in the API, using them in the raw can be very difficult — just understanding what they all are is a task in itself. This is where Visual C++ 2010 makes the life of the application developer very much easier. Visual C++ 2010 packages the Windows API in a way that structures the API functions in an object-oriented manner, and provides an easier way to use the interface in C++ with more default functionality. This takes the form of the Microsoft Foundation Classes, MFC. Also, for applications targeting the CLR, you have a facility called Windows Forms where the code necessary to create a GUI is all created automatically. All you have to do is supply the code necessary to handle the events in the way that your application requires. You'll be creating a Windows Forms application a little later in this chapter.

Visual C++ also provides Application Wizards that create basic applications of various kinds, including MFC and Windows Forms-based applications. The Application Wizard can generate a complete working application that includes all of the boilerplate code necessary for a basic Windows application, leaving you just to customize this for your particular purposes. The example in Chapter 1 illustrated how much functionality Visual C++ is capable of providing without any coding effort at all on your part. I will discuss this in much more detail when we get to write some more practical examples using the MFC Application Wizard.

## Windows Data Types

Windows defines a significant number of data types that are used to specify function parameter types and return types in the Windows API. These Windows-specific types also propagate through to functions that are defined in MFC. Each of these Windows types will map to some C++ type, but because the mapping between Windows types and C++ types can change, you should always use the Windows type where this applies. For example, in the past the Windows type WORD has been defined in one version of Windows as type unsigned short and in another Windows version as type unsigned int. On 16-bit machines these types are equivalent, but on 32-bit machines they are decidedly different so anyone using the C++ type rather than the Windows type could run into problems.

You can find the complete list of Windows data types in the documentation, but here are a few of the most common you are likely to meet:

| Type | Description |
| --- | --- |
| BOOL or BOOLEAN | A Boolean variable can have the values TRUE or FALSE. Note that this is not the same as the C++ type bool, which can have the values true or false. |
| BYTE | An 8-bit byte. |
| CHAR | An 8-bit character. |
| DWORD | A 32-bit unsigned integer that corresponds to type unsigned long in C++. |
| HANDLE | A handle to an object — a handle being a 32-bit integer value that records the location of an object in memory, or 64-bit when compiling for 64 bit. |
| HBRUSH | A handle to a brush, a brush being used to fill an area with color. |
| HCURSOR | A handle to a cursor. |
| HDC | Handle to a device context — a device context being an object that enables you to draw on a window. |
| HINSTANCE | Handle to an instance. |
| LPARAM | A message parameter. |
| LPCTSTR | LPCWSTR if _UNICODE is defined, otherwise LPCSTR. |
| LPCWSTR | A pointer to a constant null-terminated string of 16-bit characters. |
| LPCSTR | A pointer to a constant null-terminated string of 8-bit characters. |
| LPHANDLE | A pointer to a handle. |
| LRESULT | A signed value that results from processing a message. |
| WORD | A 16-bit unsigned integer, so it corresponds to type unsigned short in C++. |

I’ll introduce any other Windows types we are using in examples as the need arises. All the types used by Windows, as well as the prototypes of the Windows API functions, are contained in the header file windows.h, so you need to include this header file when you put your basic Windows program together.

## Notation in Windows Programs

In many Windows programs, variable names have a prefix, which indicates what kind of value the variable holds and how it is used. There are quite a few prefixes and they are often used in combination. For example, the prefix lpfn signifies a long pointer to a function. A sample of the prefixes you might come across is:

| PREFIX | MEANING |
| --- | --- |
| b | a logical variable of type BOOL, equivalent to int |
| by | type unsigned char; a byte |
| c | type char |
| dw | type DWORD, which is unsigned long |
| fn | a function |
| h | a handle, used to reference something. |
| i | type int |
| l | type long |
| lp | long pointer |
| n | type unsigned int |
