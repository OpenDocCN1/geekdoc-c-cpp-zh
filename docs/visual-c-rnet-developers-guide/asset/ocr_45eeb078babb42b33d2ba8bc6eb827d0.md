serves to confuse, rather than help. Message::Show() is one example of the price that you as a developer will pay for object orientation—no more global functions.

# A Quick Overview of the System.Drawing Namespace

The System.Drawing namespace contains all of the classes for displaying any type of graphic information on screen. The technique for using this namespace is completely different from anything you may have learned with Win32. For the most part, the classes are easy to understand. The best part of all is that you won't have to work a DC any longer.

We'll discuss this namespace as part of the source code in the sections that follow. The namespace contains everything you'd expect. You'll find classes for creating pens and brushes, working with bitmaps, and rendering images on screen. The first big change you'll notice is that the namespace provides enumerations of common values so you don't need to “remember” them as you develop the application. For example, if you want to create a black brush, you'll specify the Color::Black value instead of an RGB value.

The drawing commands are also easier to use than the ones found in the Win32 API. All of the drawing commands begin by defining a pen for drawing the image and a rectangle with bounding coordinates for the graphic. When working with primitives such as the arc, you'll define a starting location using an angular measurement in degrees. The end point is defined as an angular measurement from the starting point.

The bottom line is that the System.Drawing namespace provides most (but not all) of the functionality of the Win32 API with little of the inconsistency. There's one feature provided by this namespace that you won't find in the Win32 API (this will be discussed in the “Animation Techniques Using GIF Files” section of the chapter). While the GDI+ functionality provided by the System.Drawing namespace is phenomenal compared to the Win32 API, the one thing lacking is support for three-dimensional drawing. There are several likely reasons for the lack of three-dimensional drawing support. First, developers working in game programming aren't likely to show interest in managed code any time soon. Second, while the scientific community could make good use of three-dimensional drawing support, many of these developers rely on UNIX or Linux. Finally, Microsoft's focus is on the business user—a developer who can make use of two-dimensional graphics and doesn't really need the capabilities provided by three-dimensional drawing.

# Writing a Graphics Desktop Application

As mentioned during the introduction, Visual C++ is unique in the Visual Studio .NET language setup because it handles managed and unmanaged code with equal ease. In addition, you can produce native EXE applications with the same ease that you can produce applications that rely on the .NET framework.

The two sections that follow present basic graphics applications. The unmanaged code example shows how to perform basic tasks such as load bitmaps, cursors, and icons. We'll also discuss how to perform basic drawing tasks, such as using drawing primitives. The managed code example will likewise show how to work with the .NET Framework to load bitmaps, cursors, and icons. You'll also learn about drawing primitives from a .NET perspective. By comparing the two sections, you can learn about the capabilities of Windows drawing in the managed and unmanaged environments—at least where these capabilities overlap. (Remember that you'll still use unmanaged code to access features such as DirectX.)

# Using Unmanaged Code