Quartz takes care of all the tiling for you, repeatedly rendering the pattern cell to the drawing space until the entire space is painted. You can fill or stroke with a pattern. The pattern cell can be of any size you specify. If you want to see the pattern, you should make sure the pattern cell fits in the drawing space. For example, if your pattern cell is 8 units by 10 units, and you use the pattern to stroke a line that has a width of 2 units, the pattern cell will be clipped since it is 10 units wide. In this case, you might not recognize the pattern.

# # Painting Colored Patterns

The five steps you need to perform to paint a colored pattern are described in the following sections:

+   1. “Write a Callback Function That Draws a Colored Pattern Cell” (page 90)
+   2. “Set Up the Colored Pattern Color Space” (page 91)
+   3. “Set Up the Anatomy of the Colored Pattern” (page 92)
+   4. “Specify the Colored Pattern as a Fill or Stroke Pattern” (page 93)
+   5. “Draw With the Colored Pattern” (page 93)

These are the same steps you use to paint a stencil pattern. The difference between the two is how you set up color information. You can see how all the steps fit together in “A Complete Colored Pattern Painting Function” (page 93).

# # Write a Callback Function That Draws a Colored Pattern Cell

What a pattern cell looks like is entirely up to you. For this example, the code in Listing 6-1 (page 91) draws the pattern cell shown in Figure 6-2 (page 85). Recall that the black line surrounding the pattern cell is not part of the cell; it’s drawn to show the bounds of the pattern cell are larger than the rectangles painted by the code. You specify the pattern size to Quartz later.

Your pattern cell drawing function is a callback that follows this form:

```
typedef void (*CGPatternDrawPatternCallback) (
    void *info,
    CGContextRef context
);
```

You can name your callback whatever you like. The one in Listing 6-1 is named MyDrawColoredPattern. The callback takes two parameters:

+   • info, a generic pointer to private data associated with the pattern. This parameter is optional; you can pass NULL. The data passed to your callback is the same data you supply later, when you create the pattern.
+   • context, the graphics context for drawing the pattern cell.

The pattern cell drawn by the code in Listing 6-1 is arbitrary. Your code draws whatever is appropriate for the pattern you create. These details about the code are important: