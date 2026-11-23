Here is the line of code that shows this being done:

```
e.Graphics.DrawString("Simple Draw String", Font, brText,
xDraw, yDraw);
```

The Font property is a read/write property, so you can modify a control's font at runtime using any of the font creation techniques discussed in this chapter.

# .NET Compact Framework Controls Do Not Support Ambient Properties

Programmers familiar with the desktop .NET Framework might notice that .NET Compact Framework controls do not support the concept of ambient properties. On the desktop, controls use the ambient properties from the parent control if that property is not specified for the control itself. The following properties of controls in the desktop .NET Framework are ambient properties: BackColor, Cursor, Font, and ForeColor.

The built-in .NET Compact Framework controls do not support ambient properties. This means that, for example, if you want to select a new font for a group of controls, you cannot simply change the selected font in the parent for the group of controls. Instead, you must change the font for each and every individual control.

# 12.2.2 Enumerating Fonts

You can create a font by name, just by specifying the name in a Font constructor. Get a list of available fonts by enumerating the members of the InstalledFontCollection object. We illustrate font enumeration in our FontPicker sample.

# 12.2.3 A Sample Program: FontPicker

Figure 12.3 shows the FontPicker sample program. This program lets you select a font by specifying a face name, a desired size, and (by means of a menu selection) a font style. A TextBox control displays text using the resulting font.

Listing 12.2, taken from the FontPicker sample, shows how to create a font and attach it to a text box control.