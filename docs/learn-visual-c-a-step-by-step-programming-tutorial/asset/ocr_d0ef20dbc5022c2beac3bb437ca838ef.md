# **Graphics Methods**

We now know how to display graphics files (pictures) in Visual C# applications and how to do basic animations. Visual C# also offers a wealth of **graphics methods** that let us draw lines, rectangles, ellipses, pie shapes and polygons. With these methods, you can draw anything! These methods are provided by the **GDI+** (graphical device interface), an improved version of previous interfaces.

The graphics methods examined in this chapter are part of the Visual C# **Drawing** namespace. The methods are applied to **Graphics** objects. Using graphics objects is a little detailed, but worth the time to learn. There is a new vocabulary with many new objects to study. We'll cover every step. The basic approach to drawing with graphics objects will always be:

+   ➤ Create a **Graphics** object ➤ Create **Pen** objects and **Brush** objects ➤ Draw to **Graphics** object using drawing methods ➤ Dispose of Pen and Brush objects when done with them ➤ Dispose of **Graphics** object when done with it

The process is like drawing on paper. You get your paper (graphics object) and your pens and brushes. You do all your drawing and coloring and then put your supplies away!

All the drawing methods we study are **overloaded** functions. Recall this means there are many ways to invoke a function, using different numbers and types of arguments. For each drawing method, we will look at one or two implementations of that particular method. You are encouraged to examine other implementations using the Visual C# on-line help facilities.

In this chapter, we will learn about **Graphics objects**, **Pen objects**, **Brush objects** and the use of **colors**. We'll learn how to draw **lines**, draw and fill **rectangles**, draw and fill **ellipses** and draw **pie segments**. We'll use these skills to build basic plotting packages and, in Chapter 9, a simple paintbrush program. Let's get started.