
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

The PlayingModule class represents the normal playing state of the game when the player is engaged in the main gameplay. If the player chooses to manually exit, or wins the game, or loses the game, then the state will return to either the title screen or the game over screen. The source code is found in Listing 21.2, and Figure 21.2 shows the output. There isn’t much to see here, but it’s important to simulate the flow of the game with a Return button that jumps back to the title screen.

### FIGURE 21.2
The game playing module.

![](img/d41fcfb94f02022f7416ccf67661ae3f_316_0.png)

## LISTING 21.2 Source Code for the PlayingModule Class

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

The game options screen would allow the player to change the audio levels or toggle the mute option, among other settings. Figure 21.3 shows the output, which looks similar to the preceding screen—and for good reason, because these should behave in a similar way but contain unique content. Listing 21.3 contains the source code for the class.

### FIGURE 21.3 The game options module.

![](img/d41fcfb94f02022f7416ccf67661ae3f_318_0.png)

## LISTING 21.3 Source Code for the OptionsModule Class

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

The game over screen is shown in Figure 21.4. Like the previous two modules, this just displays the module name (using a Label control), and a Return button at the bottom. It would be filled in with actual content to reflect that the player either won or lost the round or the game. Does it seem as though there is a lot of duplicated code here, with the label and button and font and so forth? Don't be concerned with optimization if that occurs to you while you're looking at these source code listings. There is no real content here yet, but each module will have its own unique logic and functionality, and all we see so far is structure. Listing 21.4 contains the source code for the class.

### FIGURE 21.4 The game over module.

![](img/d41fcfb94f02022f7416ccf67661ae3f_319_0.png)

## LISTING 21.4 Source Code for the GameOverModule Class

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

Listing 21.5 contains the main source code for the example. This file contains the GameStates enumeration and shows how to instantiate (remember, that’s a fancy word that means “to create an object from the blueprint of a class”) each of the modules, and call their mutual Update( ) and Draw( ) methods. Despite having four different classes for the four modules, they are all defined as an array of IGameModule! That is the key to using these behavioral/state classes—being able to swap them at any time without rewriting much code. That array is then indexed with the state variable.

## LISTING 21.5 Main Source Code for the Example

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
