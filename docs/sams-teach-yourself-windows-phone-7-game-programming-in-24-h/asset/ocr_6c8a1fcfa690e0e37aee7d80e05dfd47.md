```
void UpdateSliders(TouchLocation touch)
{
    //update horizontal sliders
    int moving = -1;
    for (int n = 0; n < hsliders.Length; n++)
    {
        hsliders[n].Update(touch);
        if (hsliders[n].Moving moving = n;
    }

    switch(moving)
    {
        case 0:
            buttons[0].color = new Color(hsliders[0].Value, 0, 0);
            break;
        case 1:
            buttons[1].color = new Color(0, hsliders[1].Value, 0);
            break;
        case 2:
            buttons[2].color = new Color(0, 0, hsliders[2].Value);
            break;
    }

    //colorize Exit button based on colors
    buttons[3].Color = new Color(hsliders[0].Value,
        hsliders[1].Value, hsliders[2].Value);

    //update vertical slider
    if (vslider.Moving)
    {
        bgcolor = Color.CornflowerBlue;
        bgcolor.R = (byte)vslider.Value;
        bgcolor.G = (byte)vslider.Value;
        bgcolor.B = (byte)vslider.Value;
    }
}
```

```
protected override void Draw(GameTime gameTime)
{
    GraphicsDevice.Clear(bgcolor);
    spriteBatch.Begin(SpriteSortMode.Deferred,
        BlendState.AlphaBlend);

    lblTitle.Draw();

    foreach (Button b in buttons)
        b.Draw();

    foreach (HSlider hs in hsliders)
        hs.Draw();

    vslider.Draw();
    lblColor.Draw();

    spriteBatch.End();
    base.Draw(gameTime);
}
```