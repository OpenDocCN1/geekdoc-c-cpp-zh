Twenty or 30 years ago, computer users worked with text that was typed from a keyboard and displayed on a black-and-white monitor. Modern computer users expect shapes, colors, images, music, and video clips to be part of their computer experiences. C# provides many techniques for you to add eye-catching (and ear-catching) features to your applications. This chapter starts you on the path to creating appealing and artistic projects.

# UNDERSTANDING DRAWING BASICS

Applications can be more interesting to users when they contain drawings and pictures. In Microsoft Windows, you can use the Graphics Device Interface Plus (GDI+) Application Programming Interface (API) to paint and work with graphic objects on components such as windows and forms. GDI+ is a set of classes that allows applications to use graphics and formatted text on both video displays and printers. GDI+ sits between the program and the hardware and transfers data from one to the other; GDI+ interacts with device drivers on behalf of applications. In other words, GDI+ insulates the application from the graphics hardware so that programmers can create applications that work correctly on different devices.

> As you might have guessed, an earlier version of GDI+ was called GDI. GDI was a low-to-middle level of programming API, where you needed to know about the display devices on which graphics were rendered. GDI+ is a higher level of programming model, in which you do not need to know such details.

GDI+ is defined in the Drawing namespace and its five subnamespaces. All drawing code resides in one of the following namespaces:

+   >> System.Drawing
+   >> System.Drawing.Design
+   >> System.Drawing.Printing
+   >> System.Drawing.Imaging
+   >> System.Drawing.Drawing2D
+   >> System.Drawing.Text

The System.Drawing namespace provides the basic functionality for GDI+. It contains the definition of basic drawing classes and structures with “artistic” names such as Brush and Pen. Figure 16-1 shows the relationship of some of the System.Drawing classes and structures.