

## 垂直滑块控件

垂直滑块控件（即 VSlider）与 HSlider 具有完全相同的功能，但计算在垂直方向上偏移了 90 度。因此，HSlider 功能中使用的所有“X”属性在 VSlider 中都变为“Y”属性，以便其正常工作。以下是控件所需的位图（注意 button.png 是共享的）：

- vslider_bar.png
- vslider_end.png
- button.png

清单 20.5 包含了 VSlider 类的源代码。

### 清单 20.5 VSlider 类的源代码

```
public class VSlider : Control
{
    public bool MouseOver;
    public Vector2 start;
    private int p_value;
    private int p_limit;
    Sprite spTopEnd, spBottomEnd, spBar;

    public VSlider(ContentManager content, SpriteBatch spriteBatch,
        SpriteFont font) : base(content, spriteBatch, font)
    {
        scale = 1.0f;
        start = Vector2.Zero;
        Load("slider_tab");

        spTopEnd = new Sprite(content, spriteBatch);
        spTopEnd.Load("vslider_end");
        spTopEnd.origin = new Vector2(16, 9);

        spBottomEnd = new Sprite(content, spriteBatch);
        spBottomEnd.Load("vslider_end");
        spBottomEnd.origin = new Vector2(16, 0);

        spBar = new Sprite(content, spriteBatch);
        spBar.Load("vslider_bar");
        spBar.origin = new Vector2(16, 0);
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
            position.Y = start.Y + p_value;
        }
    }

    public int Limit
    {
        get { return p_limit; }
        set
        {
            p_limit = value;
            spBar.scaleV = new Vector2(1.0f, (float)
                (p_limit + this.image.Height / 2));
        }
    }

    public override void Update(TouchLocation touch)
    {
        base.Update(touch);

        Moving = false;

        if (touch.State == TouchLocationState.Moved)
        {
            Rectangle rect = Boundary();
            Point point = new Point((int)touch.Position.X,
                (int)touch.Position.Y);
            if (rect.Contains(point))
            {
                Vector2 relative = Vector2.Zero;
                relative.Y = touch.Position.Y - position.Y;
                position.Y += relative.Y;
                Value = (int)(position.Y - start.Y);

                if (position.Y < start.Y)
                    position.Y = start.Y;
                else if (p_value > p_limit)
                    position.Y -= relative.Y;

                Moving = true;
            }
        }
    }

    public override void Draw()
    {
        //draw ends
        spTopEnd.position = new Vector2(start.X, start.Y - 16);
        spTopEnd.color = this.color;
        spTopEnd.Draw();

        spBottomEnd.position = new Vector2(start.X, start.Y + 16 + p_limit);
        spBottomEnd.color = this.color;
        spBottomEnd.Draw();

        //draw middle bar
        spBar.position = new Vector2(start.X, start.Y - 16);
        spBar.color = this.color;
        spBar.Draw();

        //draw sliding circle
        base.Draw();

        //draw value text
        Vector2 size = p_font.MeasureString(p_value.ToString());
        p_spriteBatch.DrawString(p_font, p_value.ToString(), position,
            Color.Black, 0.0f, new Vector2(size.X / 2, size.Y / 2), 0.6f,
            SpriteEffects.None, zindex);
    }

    public void SetStartPosition(Vector2 pos)
    {
        position = pos;
        start = pos;
    }
}
```

## 演示 GUI 控件

GUI 演示或使用 GUI 控件的游戏的初始化代码，始终比更新和绘制控件的处理代码要复杂得多且代码量更大，因为创建和自定义一个外观美观、交互性强的 GUI 涉及大量属性。本节的示例演示了带有标签、按钮、水平滑块和垂直滑块的 GUI，功能相当完善，如图 20.1 所示。GUI 演示程序的源代码见清单 20.6。

![](img/d41fcfb94f02022f7416ccf67661ae3f_301_0.png)

**图 20.1** 该示例演示了标签、按钮和滑块。

左侧是一个用于调整背景颜色的垂直滑块。为什么？只是为了展示滑块能正常工作并做一些有趣的事情。在游戏中，VSlider 可能用于调整投石机或火炮的力量级别。事实上，这些控件的用途取决于游戏设计师，仅由程序员（或团队）实现。右侧有三个标有“红色”、“绿色”和“蓝色”的按钮。每个按钮旁边都有一个滑块。

单击按钮会将颜色分量更改为 0 到 255 之间的随机值，并自动将滑块移动到该位置。滑块也可以手动移动，这反过来会更改按钮的颜色以反映该颜色分量的变化。所有这些颜色操作的最终结果体现在屏幕右下角那个不起眼的“退出”按钮中。请注意，HSlider 和 VSlider 的 Limit 属性会更改其整体大小并定义滑动按钮的范围。三个颜色滑块的范围是 0 到 255，而较小的垂直滑块的范围是 0 到 100。

### 清单 20.6 GUI 演示程序的源代码

```
public class Game1 : Microsoft.Xna.Framework.Game
{
    GraphicsDeviceManager graphics;
    SpriteBatch spriteBatch;
    SpriteFont oldFont;
    Random rand;
    TouchLocation oldTouch;

    Label lblTitle, lblColor;
    Button[] buttons;
    HSlider[] hsliders;
    VSlider[] vsliders;
    Color bcolor;

    public Game1()
    {
        graphics = new GraphicsDeviceManager(this);
        Content.RootDirectory = "Content";
        TargetElapsedTime = TimeSpan.FromTicks(333333);
        oldTouch = new TouchLocation();
        rand = new Random();
        bcolor = Color.CornflowerBlue;
    }

    protected override void Initialize()
    {
        base.Initialize();
    }

    protected override void LoadContent()
    {
        spriteBatch = new SpriteBatch(GraphicsDevice);
        font = Content.Load<SpriteFont>("WascoSans");

        lblTitle = new Label(Content, spriteBatch, font);
        lblTitle.text = "Graphical User Interface Demo";
        lblTitle.position = new Vector2(400 - lblTitle.TextSize().X / 2, 0);

        //create buttons
        buttons[0] = new Button(Content, spriteBatch, font);
        buttons[0].text = " RED ";
        buttons[0].position = new Vector2(400, 150);
        buttons[0].textColor = Color.Red;
        buttons[0].color = Color.DarkRed;
        buttons[0].scaleEV = new Vector2(1.5f, 1.0f);

        buttons[1] = new Button(Content, spriteBatch, font);
        buttons[1].text = "GREEN";
        buttons[1].position = new Vector2(400, 230);
        buttons[1].textColor = Color.Green;
        buttons[1].color = Color.DarkGreen;
        buttons[1].scaleEV = new Vector2(1.5f, 1.0f);

        buttons[2] = new Button(Content, spriteBatch, font);
        buttons[2].text = "BLUE";
        buttons[2].position = new Vector2(400, 310);
        buttons[2].textColor = Color.Cyan;
        buttons[2].color = Color.DarkCyan;
        buttons[2].scaleEV = new Vector2(1.5f, 1.0f);

        buttons[3] = new Button(Content, spriteBatch, font);
        buttons[3].text = "Exit";
        buttons[3].position = new Vector2(750, 450);
        buttons[3].scaleEV = new Vector2(1.2f, 0.8f);

        //create horizontal sliders for color editing
        hsliders[0] = new HSlider(Content, spriteBatch, font);
        hsliders[0].SetStartPosition(new Vector2(500, 150));
        hsliders[0].color = Color.Red;
        hsliders[0].limit = 255;

        hsliders[1] = new HSlider(Content, spriteBatch, font);
        hsliders[1].SetStartPosition(new Vector2(500, 230));
        hsliders[1].color = Color.LightGreen;
        hsliders[1].limit = 255;

        hsliders[2] = new HSlider(Content, spriteBatch, font);
        hsliders[2].SetStartPosition(new Vector2(500, 310));
        hsliders[2].color = Color.Cyan;
        hsliders[2].limit = 255;

        //create vertical slider for bg color editing
        vslider = new VSlider(Content, spriteBatch, font);
        vslider.SetStartPosition(new Vector2(140, 170));
        vslider.color = Color.Yellow;
        vslider.Limit = 100;

        //create label for slider
        lblColor = new Label(Content, spriteBatch, font);
        lblColor.text = "Background Color";
    }
}
```

