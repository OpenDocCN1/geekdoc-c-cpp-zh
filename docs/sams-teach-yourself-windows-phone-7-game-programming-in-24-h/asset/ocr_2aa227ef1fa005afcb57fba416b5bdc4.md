# # Button Control

A Button is the second most common type of control needed for a rudimentary GUI system. Our Button class will load a 64x64 bitmap file called button.png (which must be in the content project). The great thing about this is that you can replace the image with one of your own. Due to the way the class works, I recommend using an image with the same dimensions but with your own “skin” theme. The button used in the example this hour is a gray box with a white outline. An important feature for a Button control is to display text and respond to user tap events. Our Button goes further by allowing its background and text colors to be changed independently for a customized look. Listing 20.3 contains the source code for the Button class.

```
LISTING 20.3 Source Code for the Button Class

public class Button : Control
{
    public string text;
    public Color shadowColor;
    public Color textColor;
    public bool UseShadow;
    public bool Tapped;

    public Button(ContentManager content, SpriteBatch spriteBatch,
        SpriteFont font)
        : base(content, spriteBatch, font)
    {
        text = "";
        color = Color.White;
        textColor = Color.White;
        shadowColor = Color.Black;
        UseShadow = true;
        Load("button");
    }

    public override void Update(TouchLocation touch)
    {
        base.Update(touch);

        Tapped = false;
        if (touch.State == TouchLocationState.Pressed)
        {
            Rectangle rect = Boundary();
            Vector2 pos = touch.Position;
            Point point = new Point((int)pos.X, (int)pos.Y);
            if (rect.Contains(point))
            {
                Tapped = true;
            }
        }
    }

    public override void Draw()
    {
        base.Draw();
    }
```