```
// Release the device context.
this->ReleaseDC(pdc);
}
```

The first thing you should notice is that this code follows the same path as the icon-loading example earlier in the chapter. However, you'll find that this example has a few interesting additions. First, notice that you must create at least a pen or a brush before you can draw anything on screen. The pen and brush describe how the application should draw the image on screen. Windows will use a pen for features such as the outer line for a rectangle. It uses the foreground brush to color the inside of a solid object. By mixing pen and brush colors and effects, you can achieve just about any effect on your drawing.

Most of the drawing primitives are straightforward. All you need to do is call the drawing primitive with the appropriate input (which normally begins with a bounding box). Drawing a line is a two-step process. You must position the caret at the starting position using the MoveTo() function and then draw the line using the DrawTo() method. Here's what the output of this part of the example looks like:

![](bbox=[0.22, 0.39, 0.58, 0.64])

# Using Managed Code

It's time to look at an example of some managed code. You'll find that Visual C++.NET does make drawing a little easier than the previous example. At least you'll find a few less inconsistencies when creating your application.

> **Note** This application produces output similar to the output produced by the UnmanagedGraph example in the previous section. As a result, this section won't show the output of the application and will concentrate on the code instead.

The wizards Microsoft provides to create managed applications are nearly invisible, which means you don't get all the nice extras provided by an MFC application. To begin this project, create a Managed C++ application. The example has a name of ManagedGraph, but you can use any name you like. You'll notice that Visual C++ creates the new application for you immediately after you click OK in the New Project dialog box.