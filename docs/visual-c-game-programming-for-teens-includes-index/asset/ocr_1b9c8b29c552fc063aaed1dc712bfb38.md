# DRAWING SHAPES AND BITMAPS WITH GDI+

![](bbox=[0.593, 0.116, 0.903, 0.376])

We are now on the verge of getting started on the Dungeon Crawler game, which is the focus of most of this book! The first chapter should have brought you up to speed on the goals for the game, while this chapter will explain how we can merge graphics with forms and controls. We will begin studying the graphics capabilities of the .NET Framework that will make it possible to build a complex game. You will learn how to detach controls from the “Form Designer” and just create them at runtime. Although future chapters will continue to need forms and controls, the graphics code will not be dependent on controls such as PictureBox. The .NET Framework has abstracted classes around the Windows Graphics Device Interface (GDI) so that we can create drawing surfaces and render shapes onto them using classes such as Graphics and Bitmap in conjunction with a PictureBox control. We will just create what is needed at runtime.

Here's what is covered in this chapter:

+   - Drawing lines
+   - Drawing rectangles
+   - Drawing text
+   - Loading a bitmap
+   - Drawing a bitmap
+   - Rotating and flipping a bitmap