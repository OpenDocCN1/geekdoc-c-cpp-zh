```
}
private void Form1_FormClosed(object sender, FormClosedEventArgs e)
{
    //delete game object
    game = null;
}
}
```

Eliminating any reusable source code by moving it into a support file is like reducing a mathematical formula, rendering the new formula more *powerful* than it was before. Any code that does *not* have to be written increases your productivity as a programmer. So, look for every opportunity to cleanly and effectively recycle code, but don't reduce just for the sake of code reuse—make sure you keep variables and functions together that belong together and don't mish-mash them all together.

# LEVEL UP!

This chapter gave us the ability to create a rendering system in code and bypass the Form Designer by creating controls at runtime instead of design time. Using this technique, we created a PictureBox for use in rendering. We also learned how to work with bitmaps and manipulate them in interesting ways that will be very useful in a game. We have now learned enough about 2D graphics programming to begin working with sprites in the next chapter!