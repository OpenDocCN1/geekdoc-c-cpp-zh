# TABLE 14-5 (continued)

| PROPERTY | DESCRIPTION |
| :--- | :--- |
| BackImageTransparentColor | Gets or sets a color that will be replaced with a transparent color when the background image is drawn. |
| BackImageWrapMode | Gets or sets the drawing mode of the background image. |
| BackSecondaryColor | Gets or sets the secondary background color. This property is used when the background uses a gradient style. |

You can control text elements with additional properties summarized in Table 14-6.

# TABLE 14-6: Properties Controlling Text Element Appearance

| PROPERTY | DESCRIPTION |
| :--- | :--- |
| Font | Gets or sets the font for the text. |
| ForeColor | Gets or sets the color of the text element. |
| ShadowColor | Gets or sets the color of the text shadow. This property can be set to any valid ARGB (alpha, red, green, blue) value. The alpha value can be used to achieve a "realistic" shadowing effect. |
| ShadowOffset | Gets or sets the shadow offset, in pixels, of the text. |
| TextOrientation | Gets or sets the orientation of the text. |
| TextStyle | Gets or sets the style of the text. The five possible styles are TextStyle .Default, TextStyle.Shadow, TextStyle.Emboss, TextStyle.Embed, and TextStyle.Frame. |

There are many other properties determining the appearance of chart elements. Most of them are refreshed in the design view as soon as you set or change them. Sometimes, the easiest way to find out what they do is to try them in design mode. If you are not sure what they are for, position to the specific property in the Properties window and press F1 to obtain the help for them.

Instead of setting series and data point colors individually, you can use Palette objects that define a set of colors. The Chart.Palette property defines a set of default colors to use for series and data points. The Series.Palette property likewise defines a set of default colors to use for its data points. Use these properties to give your series and data points a specific look. To specify a custom palette for the Chart control, use the Chart.PaletteCustomColors property. This property takes precedence over Chart.Palette. Likewise, to specify a custom palette for a series, use the Series.PaletteCustomColors property.

The Chart control can smooth the sharp color gradients by using anti-aliasing. This makes the chart image much more pleasing to the viewer’s eyes. To do this, set the Chart.AntiAliasing property to AntiAliasingStyles.Text, AntiAliasingStyles.Graphics, or AntiAliasingStyles.All.