![](bbox=[0.106, 0.102, 0.882, 0.526])

Figure 6.14
All empty tiles have been filled with the grass tile.

would take a lot of explanation to create the GUI from scratch here in this chapter. So, I'm going to recommend you open the project that is included in this chapter's resource files to see the Form. We'll go over the source code for the editor so you can see how it all works—the source is like the glue that makes the Form controls work together.

# Importance of the Tile Palette

Let's consider the tile palette, which is arguably the most important part of the editor (refer back to Figure 6.10 to see the tiles). The tile palette is fixed for now with the tiles we need for the game at this point, but since the palette is a PictureBox with an associated Graphics and Bitmap object, we can modify it as