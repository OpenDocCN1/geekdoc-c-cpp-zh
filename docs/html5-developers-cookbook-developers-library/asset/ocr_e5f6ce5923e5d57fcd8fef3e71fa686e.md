Once the lines are drawn for the grid, you then want to add the intersection points and their coordinates. To draw the points, you will draw a circle at each point with the tool, which you will look at in further detail later in the chapter. At each point, you also display the text of the coordinate with the fillText method. By default, the text will be left and top aligned, which is fine for all the points of the grid, except the right-most column and bottom-most row. If you displayed these points without changing the text alignment, then the text would not be visible because it would be drawn on the context but out of the canvas viewing area. Instead, the code will determine whether the point is in either the last column or the bottom row and modify the alignment for that position.

> Note
> Since the canvas is based on pixel manipulation, in a two-dimensional world the order in which you draw on the canvas is very important. There is no concept of layers in the Canvas API, so the order in which you build a drawing up will better determine the final product. For example, if you add the text for a signpost to the canvas prior to drawing the sign with a solid background, then your text will be covered up. Instead, you would draw your sign background and then draw your text on top.

You have just drawn your first canvas drawing and at the same time learned how the grid system works with the canvas context. Now let’s look at the basic drawing shapes or methods of the canvas functionality, along with some of the effects that are available.

# Canvas Tools

The canvas provides a basic set of tools, as shown next, from which you can create a wide range of simple and complex shapes on the canvas. In this recipe, you will learn briefly about each of these tools and see some quick samples of each tool.

+   - Rectangle: Draws a rectangle at a specific location with a specific width and height
+   - Line: Creates a line from point A to point B
+   - Path: Creates a path using one or more lines or curves
+   - Arc: Creates an arc given particular dimensions and employed to also create circles
+   - Curve: Creates one of two types of curves: Bezier or Quadratic

# BEGINNER RECIPE: Making Simple Shapes and Lines

In this recipe, you will draw simple shapes such as a square and triangle and learn how to draw lines and paths.