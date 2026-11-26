located) will not overwrite the background of the screen. Just be sure to save the file using a bitmap file format that supports transparency and works with XNA. The most common formats are PNG and TGA.

# FIGURE 5.8 The asteroid image now has a masked transparency layer.

![](bbox=[0.37, 0.2, 0.77, 0.54])

# Summary

This hour began a journey that will last for essentially the rest of the book. Most of our attention will be on 2D graphics in upcoming chapters, with all the variations of the SpriteBatch.Draw() method and the special effects that are possible with it. Being able to add a bitmap file to the project (with transparency information), and then load and draw it, is essential for every XNA programmer.

# Q&A

Q. Transparency (via alpha channel) is very important in the bitmaps used in a game. What happens if a game character is not saved with transparency in the bitmap file?

A. The background pixels around the character will draw, erasing the background, and the bitmap will look like a square image on the screen.