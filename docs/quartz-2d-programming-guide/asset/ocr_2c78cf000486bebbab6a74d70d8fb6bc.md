# # Color and Color Spaces

Devices (displays, printers, scanners, cameras) don't treat color the same way; each has its own range of colors that the device can produce faithfully. A color produced on one device might not be able to be produced on another device.

To work with color effectively and to understand the Quartz 2D functions for using color spaces and color, you should be familiar with the terminology discussed in Color Management Overview. That document discusses color perception, color values, device-independent and device color spaces, the color-matching problem, rendering intent, color management modules, and ColorSync.

In this chapter, you'll learn how Quartz represents color and color spaces, and what the alpha component is. This chapter also discusses how to:

+   - Create color spaces
+   - Create and set colors
+   - Set rendering intent

# ## About Color and Color Spaces

A color in Quartz is represented by a set of values. The values are meaningless without a color space that dictates how to interpret color information. For example, the values in Table 4-1 all represent the color blue at full intensity. But without knowing the color space or the allowable range of values for each color space, you have no way of knowing which color each set of values represents.

Table 4-1 Color values in different color spaces

| Values | Color space | Components |
|---|---|---|
| 240 degrees, 100%, 100% | HSB | Hue, saturation, brightness |
| 0, 0, 1 | RGB | Red, green, blue |
| 1, 1, 0, 0 | CMYK | Cyan, magenta, yellow, black |
| 1, 0, 0 | BGR | Blue, green, red |

If you provide the wrong color space, you can get quite dramatic differences, as shown in Figure 4-1. Although the green color is interpreted the same in BGR and RGB color spaces, the red and blue values are flipped.