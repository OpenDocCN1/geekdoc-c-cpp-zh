```
Style[grid[{
    {Style["Image", Bold, Red],
    {"Color space", "RGB"},
    {"Dimensions", "{1080,720}"}
}, Alignment -> Left, Frame -> True, Dividers -> All],
FontFamily -> "Times"]
```

| Image | |
| :--- | :--- |
| Color space | RGB |
| Dimensions | {1080,720} |

Notice how the **Style** command applied to the entire grid to change the font to Times, but the word "Image" is still bold and colored in red, thanks to the additional **Style** command used on that content.

Since the purpose of these functions is to create nice layouts, minimizing the input cells is normally appropriate; that allows the focus of the presentation to be on the content instead of the code. The following screen shot shows an example of a presentation where the input cell for the **Grid** command is collapsed; only the output is shown, resulting in a clean appearance.