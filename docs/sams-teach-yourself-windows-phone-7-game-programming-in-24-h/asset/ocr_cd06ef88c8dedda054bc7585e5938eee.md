# # Adding Rendering Support for Z-Buffering

To use a z-buffer for prioritized drawing, a change must be made to the call to SpriteBatch.Begin(), which gets drawing started in the main program code. No change is made to SpriteBatch.End(). There are actually five overloads of SpriteBatch.Begin()! The version we want requires just two parameters: SpriteSortMode and BlendState. Table 16.1 shows the SpriteSortMode enumeration values.

# TABLE 16.1 SpriteSortMode Enumeration

| Item | Description |
| :--- | :--- |
| Deferred | Sprites are drawn when End is called in one batch. |
| Immediate | Sprites will be drawn with each Draw call. |
| Texture | Sprites are sorted by texture prior to drawing. |
| BackToFront | Sprites are sorted by depth in back-to-front order prior to drawing. |
| FrontToBack | Sprites are sorted by depth in front-to-back order prior to drawing. |

The default sorting mode is Deferred, which is what SpriteBatch uses when the default Begin() is called. For z-index ordering, we will want to use either BackToFront or FrontToBack. There is very little difference between these two except the weight direction of each sprite's z-index.

When using BackToFront, smaller z-index values have higher priority, with 0.0 being drawn over other sprites within the range up to 1.0.

When using FrontToBack, the opposite is true: Larger z-index values (such as 1.0) are treated with higher priority than lower ones (such as 0.0).

It works best if you just choose one and stick with it to avoid confusion. If you think of a z-index value of 1.0 being "higher" in the screen depth, use FrontToBack. If 0.0 seems to have a higher priority, use BackToFront.

In our example, we will use FrontToBack, with larger values for the z-index having higher priority.