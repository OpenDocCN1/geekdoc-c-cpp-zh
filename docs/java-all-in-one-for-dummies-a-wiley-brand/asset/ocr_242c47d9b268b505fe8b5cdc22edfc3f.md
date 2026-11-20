Here a color with full red, full green, and no blue is created, resulting in bright yellow.

If all three constituent colors are 0, the resulting color is black. If all three are 255, the result is white. And if all three values are the same, falling somewhere between 0 and 255, the result is a shade of gray.

Because color numbers can be confusing to work with and hard to remember, the Color class provides several static constants that give you predefined colors:

+   * BLACK
+   * GRAY
+   * MAGENTA
+   * RED
+   * BLUE
+   * GREEN
+   * ORANGE
+   * WHITE
+   * CYAN
+   * LIGHT_GRAY
+   * PINK
+   * YELLOW
+   * DARK_GRAY

Here's a statement that creates a Color object that represents the color red:

```
Color c = Color.RED;
```

Colors also have a characteristic called alpha, which indicates the color transparency. By default, alpha is set to 255; therefore, the color isn't transparent. If you want to set a different alpha value, you can call a second Color constructor that accepts the alpha value as a fourth parameter, as in this example:

```
Color c = new Color(255, 0, 0, 128);
```

Here the color is semitransparent.

The following paragraphs describe a few additional details worth knowing about the Color class:

+   * Color objects are immutable; no set methods let you change a color.
+   * You can get the red, green, blue, and alpha values by using the getRed, getGreen, getBlue, and getAlpha methods.
+   * You can use the brighter method to create a color that's brighter than the current color. Likewise, the darker method returns a Color object that's a little darker than the current color. These methods work by increasing the red, green, and blue values but keeping them in proportion to one another.