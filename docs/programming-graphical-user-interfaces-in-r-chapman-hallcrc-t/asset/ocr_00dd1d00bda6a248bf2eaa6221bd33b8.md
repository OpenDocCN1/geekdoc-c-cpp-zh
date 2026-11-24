![](bbox=[0.235, 0.085, 0.715, 0.405])

Figure 17.3: A scrollable frame widget (cf. Example 20.7) showing the available fonts on a system.

```
tmp <- tkfont.metrics("TkTextFont", "linespace" = NULL)
font_height <- as.numeric(tclvalue(tmp))
#
c(width = font_width, height = font_height)
```

```
width height
10 14
```

# Images

Many tcltk widgets, including both labels and buttons, can show images (in these cases, either with or without an accompanying text label). Constructing images to display is similar to constructing new fonts, in that a new image object is created and can be reused by various widgets. This shared use of resources reduces memory consumption and is an example of the flyweight design pattern.

Images are created by the tkimage.create function. The following command shows how an image object can be made from the file tclp.gif in the current directory:

```
tkimage.create("photo", "::img::tclLogo", file = "tclp.gif")
```