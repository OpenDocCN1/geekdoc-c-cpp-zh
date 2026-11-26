Draw() is where the error handling process comes into play.

```
protected override void Draw(GameTime gameTime)
{
    GraphicsDevice.Clear(Color.Black);
    spriteBatch.Begin();

    //experimental error handler
    if (errorState)
    {
        spriteBatch.DrawString(ErrorFont, "CRITICAL ERROR",
            Vector2.Zero, Color.Red);
        spriteBatch.DrawString(ErrorFont, errorMessage,
            new Vector2(0,100), Color.Red);
    }
    else
    {
        sun.Draw();
    }

    spriteBatch.End();
    base.Draw(gameTime);
}
```

When run again with the new error handling code in place, the previous exception error now becomes a nice in-game notification, as shown in Figure 6.4.

![](bbox=[0.13, 0.55, 0.72, 0.8])

**FIGURE 6.4** The exception error has been handled nicely.

# ## Summary

We've just scratched the surface of what will be possible with the new Sprite class in this hour. Over the next several chapters, the class will be enhanced significantly, making it possible—with properties and methods—to perform transformations