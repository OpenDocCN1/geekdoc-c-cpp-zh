# LISTING 20.4 Source Code for the HSlider Class

```
```csharp
public class HSlider : Control
{
    public bool Moving;
    public Vector2 start;
    public int p_value;
    private int p_limit;
    Sprite spriteLeftEnd, spriteRightEnd, spBar;

    public HSlider(ContentManager content, SpriteBatch spriteBatch,
        SpriteFont font)
        : base(content, spriteBatch, font)
    {
        scale = 1.0f;
        start = Vector2.Zero;

        Load("slider_tab");

        sprLeftEnd = new Sprite(content, spriteBatch);
        sprLeftEnd.Load("hslider_end");
        sprLeftEnd.Origin = new Vector2(0, 16);

        sprRightEnd = new Sprite(content, spriteBatch);
        sprRightEnd.Load("hslider_end");
        sprRightEnd.Origin = new Vector2(0, 16);

        spBar = new Sprite(content, spriteBatch);
        spBar.Load("hslider_bar");
        spBar.Origin = new Vector2(0, 16);
        Limit = 100;
    }

    public int Value
    {
        get { return p_value; }
        set
        {
            p_value = value;
            if (p_value < 0) p_value = 0;
            if (p_value > p_limit) p_value = p_limit;
            position.X = start.X + p_value;
        }
    }

    public int Limit
    {
        get { return p_limit; }
        set
        {
            p_limit = value;
            spBar.scaleY = new Vector2((float)
                (p_limit + this.image.Width+1), 1.0f);
        }
    }
}
```
```