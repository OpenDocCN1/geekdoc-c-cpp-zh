```
touch.Position.Y - size.Y / 2);
}
base.Update(gameTime);
}
```

4. Print the message on the screen at the touch coordinates.

```
protected override void Draw(GameTime gameTime)
{
    GraphicsDevice.Clear(Color.CornflowerBlue);

    spriteBatch.Begin();
    spriteBatch.DrawString(MoireBold24, text, position, Color.White);
    spriteBatch.End();

    base.Draw(gameTime);
}
```

Figure 4.1 shows the output of the program running in the WP7 emulator. Although the static figure doesn’t show movement, the message “Touch Screen Demo” moves on the screen with touch input. On a real Windows Phone device, this would work with finger input on the screen.

> The Windows Phone hardware specification calls for at least four simultaneous touchscreen inputs!

![](bbox=[0.28, 0.58, 0.86, 0.83])

# How to Simulate More Inputs

What if you really do have a great design for a multitouch game but have no way to test it (that is, you do not have a WP7 device or a touchscreen for your Windows