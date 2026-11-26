

```
Label lblTitle;
Button[] btnMenu;

public TitleScreenModule(Game1 game)
{
    this.game = game;
}

public void LoadContent(ContentManager content)
{
    font = content.Load<SpriteFont>("WascoSans");
    guifont = content.Load<SpriteFont>("GUIFont");

    lblTitle = new Label(content, game.spriteBatch, font);
    lblTitle.text = "Title Screen";
    Vector2 size = font.MeasureString(lblTitle.text);
    lblTitle.position = new Vector2(400 - size.X / 2, 10);

    btnMenu = new Button[4];
    btnMenu[0] = new Button(content, game.spriteBatch, guifont);
    btnMenu[0].text = "Start Game";
    btnMenu[0].position = new Vector2(400, 160);
    btnMenu[0].scaleV = new Vector2(3.0f, 1.2f);

    btnMenu[1] = new Button(content, game.spriteBatch, guifont);
    btnMenu[1].text = "Options";
    btnMenu[1].position = new Vector2(400, 250);
    btnMenu[1].scaleV = new Vector2(3.0f, 1.2f);

    btnMenu[2] = new Button(content, game.spriteBatch, guifont);
    btnMenu[2].text = "Game Over";
    btnMenu[2].position = new Vector2(400, 340);
    btnMenu[2].scaleV = new Vector2(3.0f, 1.2f);

    btnMenu[3] = new Button(content, game.spriteBatch, guifont);
    btnMenu[3].text = "Exit";
    btnMenu[3].position = new Vector2(400, 430);
    btnMenu[3].scaleV = new Vector2(3.0f, 1.2f);
}

public void Update(TouchLocation touch, GameTime gameTime)
{
    int tapped = -1;
    int n = 0;
    foreach (Button btn in btnMenu)
    {
        btn.Update(touch);
        if (btn.Tapped)
            tapped = n;

        n++;
    }

    switch (tapped)
    {
        case 0:
            game.gameState = Game1.GameStates.PLAYING;
            break;
        case 1:
            game.gameState = Game1.GameStates.OPTIONS;
            break;
        case 2:
            game.gameState = Game1.GameStates.GAMEOVER;
            break;
        case 3:
            game.Exit();
            break;
    }
}

public void Draw(GameTime gameTime)
{
    lblTitle.Draw();
    foreach (Button btn in btnMenu)
    {
        btn.Draw();
    }
}
```

## PlayingModule

PlayingModule 类表示游戏的正常游玩状态，即玩家正在进行主游戏时的状态。如果玩家选择手动退出，或者赢得游戏，或者输掉游戏，则状态将返回到标题屏幕或游戏结束屏幕。源代码位于清单 21.2，图 21.2 显示了输出。这里没什么可看的，但使用返回按钮模拟游戏流程很重要，该按钮可跳回标题屏幕。

### 图 21.2
游戏玩法模块。

![](img/d41fcfb94f02022f7416ccf67661ae3f_316_0.png)

## 清单 21.2 PlayingModule 类的源代码

```
class PlayingModule : IGameModule
{
    Game1 game;
    SpriteFont font;
    SpriteFont guifont;
    Label lblTitle;
    Button btnReturn;

    public PlayingModule(Game1 game)
    {
        this.game = game;
    }

    public void LoadContent(ContentManager content)
    {
        font = content.Load<SpriteFont>("WascoSans");
        guifont = content.Load<SpriteFont>("GUIFont");

        lblTitle = new Label(content, game.spriteBatch, font);
        lblTitle.text = "Game Play Screen";
        Vector2 size = font.MeasureString(lblTitle.text);
        lblTitle.position = new Vector2(400 - size.X / 2, 10);

        btnReturn = new Button(content, game.spriteBatch, guifont);
        btnReturn.text = "Return";
        btnReturn.position = new Vector2(400, 430);
        btnReturn.scale = new Vector2(3.0f, 1.2f);
    }

    public void Update(TouchLocation touch, GameTime gameTime)
    {
        btnReturn.Update(touch);
        if (btnReturn.Tapped)
            game.gameState = Game1.GameStates.TITLE;
    }

    public void Draw(GameTime gameTime)
    {
        lblTitle.Draw();
        btnReturn.Draw();
    }
}
```

## OptionsModule

游戏选项屏幕允许玩家更改音频电平或切换静音选项，以及其他设置。图 21.3 显示了输出，它看起来与前一个屏幕类似——这是有充分理由的，因为这些模块的行为应该相似，但包含独特内容。清单 21.3 包含该类的源代码。

### 图 21.3 游戏选项模块。

![](img/d41fcfb94f02022f7416ccf67661ae3f_318_0.png)

## 清单 21.3 OptionsModule 类的源代码

```
class OptionsModule : IGameModule
{
    Game1 game;
    SpriteFont font;
    SpriteFont guifont;
    Label lblTitle;
    Button btnReturn;

    public OptionsModule(Game1 game)
    {
        this.game = game;
    }

    public void LoadContent(ContentManager content)
    {
        font = content.Load<SpriteFont>("WascoSans");
        guifont = content.Load<SpriteFont>("GUIFont");

        lblTitle = new Label(content, game.spriteBatch, font);
        lblTitle.text = "Options Screen";
        Vector2 size = font.MeasureString(lblTitle.text);
        lblTitle.position = new Vector2(400 - size.X / 2, 10);
        btnReturn = new Button(content, game.spriteBatch, guifont);
        btnReturn.text = "Return";
        btnReturn.position = new Vector2(400, 430);
        btnReturn.scaleV = new Vector2(3.0f, 1.2f);
    }

    public void Update(TouchLocation touch, GameTime gameTime)
    {
        btnReturn.Update(touch);
        if (btnReturn.Tapped)
            game.gameState = Game1.GameStates.TITLE;
    }

    public void Draw(GameTime gameTime)
    {
        lblTitle.Draw();
        btnReturn.Draw();
    }
}
```

## GameOverModule

游戏结束屏幕如图 21.4 所示。与前两个模块一样，它只是显示模块名称（使用 Label 控件），并在底部有一个返回按钮。它将填充实际内容，以反映玩家是赢了还是输了这一轮或整个游戏。这里看起来是否有大量重复代码，包括标签、按钮、字体等等？如果你在查看这些源代码清单时担心优化问题，请不要担心。这里目前没有实际内容，但每个模块都将有其独特的逻辑和功能，目前我们看到的只是结构。清单 21.4 包含该类的源代码。

### 图 21.4 游戏结束模块。

![](img/d41fcfb94f02022f7416ccf67661ae3f_319_0.png)

## 清单 21.4 GameOverModule 类的源代码

```
class GameOverModule : IGameModule
{
    Game1 game;
    SpriteFont font;
    SpriteFont guifont;
    Label lblTitle;
    Button btnReturn;

    public GameOverModule(Game1 game)
    {
        this.game = game;
    }

    public void LoadContent(ContentManager content)
    {
        font = content.Load<SpriteFont>("WascoSans");
        guifont = content.Load<SpriteFont>("GUIFont");

        lblTitle = new Label(content, game.spriteBatch, font);
        lblTitle.text = "Game Over Screen";
        Vector2 size = font.MeasureString(lblTitle.text);
        lblTitle.position = new Vector2(400 - size.X / 2, 10);

        btnReturn = new Button(content, game.spriteBatch, guifont);
        btnReturn.text = "Return";
        btnReturn.position = new Vector2(400, 430);
        btnReturn.scale = new Vector2(3.0f, 1.2f);
    }

    public void Update(TouchLocation touch, GameTime gameTime)
    {
        btnReturn.Update(touch);
        if (btnReturn.Tapped)
            game.gameState = Game1.GameStates.TITLE;
    }

    public void Draw(GameTime gameTime)
    {
        lblTitle.Draw();
        btnReturn.Draw();
    }
}
```

## Game1

清单 21.5 包含示例的主源代码。此文件包含 GameStates 枚举，并展示了如何实例化（记住，这是一个花哨的词，意思是“从类的蓝图中创建对象”）每个模块，并调用它们各自的 Update() 和 Draw() 方法。尽管有四个不同的类对应四个模块，但它们都定义为 IGameModule 的数组！这是使用这些行为/状态类的关键——能够随时交换它们而无需重写大量代码。然后使用状态变量对该数组进行索引。

## 清单 21.5 示例的主源代码

```
public class Game1 : Microsoft.Xna.Framework.Game
{
    public enum GameStates
    {
        TITLE = 0,
        PLAYING = 1,
        OPTIONS = 2,
        GAMEOVER = 3
    }
```

