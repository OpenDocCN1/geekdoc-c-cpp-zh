```
// Draw text string.
g.DrawString(this.Text, Font, brBlack, xDraw,
             yDraw, sf);

// Draw reference cross-hairs.
g.DrawLine(penBlack, (int)xDraw, 0, (int)xDraw,
           this.Height);
g.DrawLine(penBlack, 0, (int)yDraw, this.Width,
           (int)yDraw); }
```

# 12.4 Conclusion

As this chapter showed, a graphical programming environment gives you a lot of control over drawing text. Most of the control for text drawing comes from creating a font, an abstraction that refers to more than just the size and face name of the drawn text. It also refers to the style of the text, as well as the rotation. Once you select a font, you have a great degree of control in how and where the text is placed. You have the freedom—and the associated challenge—of placing text with pixel-level resolution. Such control means that Compact Framework programs can create whatever visual effects you need from your text output.