# Table 3-3 Line cap styles

| Style | Appearance | Description |
|---|---|---|
| Butt cap | [Visual: thick black line with flat ends] | Quartz squares off the stroke at the endpoint of the path. There is no projection beyond the end of the path. |
| Round cap | [Visual: thick black line with rounded ends] | Quartz draws a circle with a diameter equal to the line width around the point where the two segments meet, producing a rounded corner. The enclosed area is filled in. |
| Projecting square cap | [Visual: thick black line with squared ends extending slightly] | Quartz extends the stroke beyond the endpoint of the path for a distance equal to half the line width. The extension is squared off. |

A closed subpath treats the starting point as a junction between connected line segments; the starting point is rendered using the selected line-join method. In contrast, if you close the path by adding a line segment that connects to the starting point, both ends of the path are drawn using the selected line-cap method.

A line dash pattern allows you to draw a segmented line along the stroked path. You control the size and placement of dash segments along the line by specifying the dash array and the dash phase as parameters to CGContextSetLineDash:

```
void CGContextSetLineDash (
   CGContextRef ctx,
   float phase,
   const float lengths[],
   size_t count
);
```

The elements of the lengths parameter specify the widths of the dashes, alternating between the painted and unpainted segments of the line. The phase parameter specifies the starting point of the dash pattern. Figure 3-11 shows some line dash patterns.

# Figure 3-11 Examples of line dash patterns

![](bbox=[0.17, 0.63, 0.72, 0.78])

The stroke color space determines how the stroke color values are interpreted by Quartz. You can also specify a Quartz color (CGColorRef data type) that encapsulates both color and color space. For more information on setting color space and color, see “Color and Color Spaces” (page 67).