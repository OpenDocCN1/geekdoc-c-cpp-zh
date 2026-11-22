The most common usage of N-patch textures is for graphic elements in in-game user interfaces:

+   - Buttons: A 9-patch button graphic can resize dynamically as text, or the button size changes.
+   - Panels and boxes: UI panels or dialogue boxes can expand without distorting the decorative borders or corners.
+   - Progress bars: The central part of a progress bar stretches, but the ends remain fixed.

Our demo class NPatchDemo demonstrates how to set up the necessary information to draw an N-patch texture. In the Create() function:

```
void NPatchDemo::Create()
{
    Image art = LoadImage(".../.../resources/textures/uibkgd.png");
    _npatchTex = LoadTextureFromImage(art);
    UnloadImage(art);
    Rectangle r = { 0.0f, 0.0f, 721.0f, 289.0f };
    _ninePatchInfo = { r, 63, 54, (int)r.width - 665, (int)r.height - 239,
    NPATCH_NINE_PATCH };
    //...
}
```

In the above code snippet, after we load an image as a texture and store it in _npatchTex, the variable of the C Structure NpatchInfo,_ninePatchInfo, specifies the region in the source texture and the left/top/right/bottom offset of each side to create the slices.

Once we get the graphics image and N-patch settings ready, we can actually render it on the screen. We call the N-patch rendering API in the Draw2D() function in the following code snippet:

```
Vector2 origin = { _npatchTex.width * 0.5f, _npatchTex.height * 0.5f };
DrawTextureNPatch(_npatchTex, _ninePatchInfo, _dest, origin, 0.0f, WHITE);
```

Here, the DrawTextureNPatch() function takes NPatchInfo and the source texture to render the scaled result as specified in the _dest rectangle.

Let's draw the same UI background texture with two different sizes to show how an N-patch texture works in Figure 4.12: