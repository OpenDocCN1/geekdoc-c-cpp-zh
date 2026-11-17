
9. Use the dataset from Exercise 8 and bin the values into bins of 1 to 5, 5 to 15 and 15 to 30.

10. Use the **ThermometerGauge** and **Manipulate** commands to visualize a gauge for the expression 6 x, where the gauge values range from 0 to 20 and x can range from 1 to 3 in steps of 0.1.

## CHAPTER 12

## Styling and Customizing Graphics

### Introduction

Many of the graphics examples so far have used Mathematica's default options for styling the results. While the default styling is designed to be useful and very aesthetically pleasing, certain graphics may require a degree of customization to emphasize information, highlight features or conform to style guidelines. This chapter outlines the scope for how graphics may be customized, including changing colors, themes, tick marks, labels, frames and viewing windows, or adding legends, grid lines, filling or textures.

### Using Options with Graphics

Mathematica gives users a great deal of control over the appearance of results. This control is harnessed through the use of options, which are additional arguments to commands that can be used to control the behavior of results, like changing colors, themes and styling elements.

For example, the default appearance of the plot of sin(x) from 0 to 2 Pi looks as follows.

```
Plot[Sin[x], {x, 0, 2 Pi}]
```

![](img/60910083cb2403a38f4aea323205abb9_174_0.png)

The use of an option, like PlotTheme, can change the default color. Options are added to the command syntax and are separated from the other arguments by commas. Options take the form OptionName → OptionValue, like this example that applies a scientific theme to the appearance of a plot.

```
Plot[Sin[x], {x, 0, 2 Pi}, PlotTheme -> "Scientific"]
```

![](img/60910083cb2403a38f4aea323205abb9_175_0.png)

As you typed the preceding command, you were presented with a visual list of choices for different types of plot themes. Mathematica's Code Assistance features extend to autocompletion on option values, which is incredibly handy when adding options to plots or other types of commands.

Multiple options can be used with a single command. For example, to change the appearance of the curve itself, the option PlotStyle can be used to specify that the curve should be purple instead of the default chosen by the plot theme. When multiple options are added to a plot, they are separated by commas.

```
Plot[Sin[x], {x, 0, 2 Pi}, PlotTheme -> "Scientific",
PlotStyle -> Purple]
```

![](img/60910083cb2403a38f4aea323205abb9_175_1.png)

You may be wondering why the option setting for PlotTheme is given as a string ("Scientific"), but the option setting for PlotStyle is not (Purple). Some option settings are names, and they are given in the form of strings. Others, like Purple, are actually symbols that represent something. You can check this by evaluating Purple in an input cell; you will see that its output is a swatch representing RGB values for the color purple.

Notice how the other elements of this particular PlotTheme setting, like drawing a frame around the plot, were maintained even though a second option, PlotStyle, was used to override the color. And still more options can be applied, such as to add filling and a plot label.

```
Plot[Sin[x], {x, 0, 2 Pi}, PlotTheme -> "Scientific",
PlotStyle -> Purple, Filling -> Bottom, PlotLabel -> "my plot of sin(x)"]
```

![](img/60910083cb2403a38f4aea323205abb9_176_0.png)

If you add lots of options to a command, you may find it easier to introduce line breaks to separate each option, or group of options, on separate lines. That is perfectly fine and a matter of personal preference. Mathematica will ignore whitespace in input cells, so feel free to format your code in a manner that makes the most sense to you.

Some options can take multiple arguments themselves, in which case they are enclosed in a list. One example is PlotStyle, which allows the user to specify different types of styling controls, like color, thickness and dashing, in a single command. The desired options values are passed in the form of a list enclosed by curly braces.

```
Plot[Sin[x], {x, 0, 2 Pi}, PlotTheme -> "Scientific",
PlotStyle -> {Purple, Thick, Dashed}, Filling -> Bottom, PlotLabel -> "my plot of sin(x)"]
```

![](img/60910083cb2403a38f4aea323205abb9_176_1.png)

Similar to Purple, Dashed and Thick are symbols themselves, and evaluating them in an input cell will reveal their underlying structure. This chapter will also outline how to choose specific shades of color, thickness and dashing styles to employ an even higher degree of customization.

Free-form input can also be used to specify options to a limited degree. The following example uses free-form input to adjust the appearance of a plot.

```
plot sin(x) with thick, red dashing »
Result
Show[Plot[Sin[x], {x, -6.6, 6.6},
PlotStyle -> Directive[Thick, Red, Dashing[Medium]]]]
```

![](img/60910083cb2403a38f4aea323205abb9_177_0.png)

Not every option can be specified using free-form input, but it can sometimes work for simple things like colors and dashing. Of course, once the syntax for a specific Wolfram Language option name is known, it is generally better to use that option directly.

Multiple approaches can be used to apply options to graphics, and four of them will be discussed in this chapter: interactive customization with the Suggestions Bar, interactive customization with Drawing Tools, creating option templates with the Assistant palettes and direct use of options with Wolfram Language commands.

### Interactive Customization with the Suggestions Bar

As introduced in an earlier chapter, the Suggestions Bar automatically recommends additional commands to apply once an operation is performed. When an output contains graphics, the Suggestions Bar may recommend common styling options, such as adding a frame, changing the axes or styling the plot itself.

A common option for plots is PlotTheme, which changes multiple styling elements at the same time. Changing the plot theme is one of the suggestions that may be returned by the Suggestions Bar when the output of a plot is selected. Clicking "theme..." in the list of suggestions brings up a menu from which different settings for PlotTheme can be previewed, and once a desired one is chosen, clicking Done will apply the option and print its Wolfram Language syntax.

![](img/60910083cb2403a38f4aea323205abb9_178_0.png)

Some suggestions from the Suggestions Bar will open interactive menus to add elements like labels, and others will have choices for changing axes and background colors, adjusting sizes, and changing thickness and dashing of curves.

You may notice that applying some graphics options from the Suggestions Bar will result in the creation of new cells that use the Show command. If you end up with a series of input and output cells and you wish to condense them, you can click the icon to roll up inputs, which will compress the inputs into a single cell with all of the options applied.

### Interactive Customization with Drawing Tools

For those who prefer a point-and-click experience, the Drawing Tools palette provides an excellent interface for customizing graphics. Click the Graphics menu and choose Drawing Tools to launch a palette with a variety of buttons for operations that can be used to edit an existing graphic, such as changing its color and thickness.

![](img/60910083cb2403a38f4aea323205abb9_179_0.png)

To edit an existing graphic, it must first be selected. Single-clicking a graphic will draw an orange bounding box around the entire output with square markers on the perimeter that can be used for resizing, but single-clicking will not select the graphic for editing. Double-clicking a graphic will select it for editing; in the case of a plot, this means double-clicking the curve itself.

![](img/60910083cb2403a38f4aea323205abb9_180_0.png)

Notice the orange bounding box that surrounds the entire graphic when the graphic is single-clicked.

![](img/60910083cb2403a38f4aea323205abb9_180_1.png)

Notice both the orange and gray bounding boxes that surround and highlight the selected graphic (in this case, the plot) when the graphic is double-clicked.

> What is the benefit of single-clicking a graphic if it can only be edited after double-clicking? Double-clicking allows editing, which includes customization with Drawing Tools, but it is also possible to inadvertently move curves or objects in the graphic such that they no longer correspond to the original equation. Single-clicking only selects the graphic as a whole and not any of the individual elements; as such, if you single-click, you cannot accidentally move the graphic from its original position. A good rule is: if you want to copy and paste, then single-click; if you want to edit elements, then double-click.
