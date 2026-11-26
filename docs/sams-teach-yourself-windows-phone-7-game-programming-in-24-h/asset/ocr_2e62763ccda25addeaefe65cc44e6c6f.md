```
public void Draw(GameTime gameTime)
{
	b1Title.Draw();
	btnAudio.Draw();
	btnReturn.Draw();
}
}
```

# TitleScreenModule Class

The TitleScreenModule class has seen some major improvements since the early/crude version shown in an earlier hour: Now the buttons are colorful and rotate around a huge version of the animated black hole borrowed right out of the actual gameplay. See Figure 24.3 for the picture, and Listing 24.4 for the code.

FIGURE 24.3 The title screen features rotating buttons.

![](bbox=[0.28, 0.38, 0.86, 0.62])

> **Watch Out**
> 
> What happens to the buttons if you wait too long to make a selection? Actually, nothing! But it would be fun if they would fall into the black hole when the player waits too long!

# LISTING 24.4 Source Code for the TitleScreenModule Class

```
class TitleScreenModule : IGameModule
{
	Game1 game;
	Label btnTitle;
	Button[] btnMenu;
	MassiveObject blackHole;
	MassiveObject superCore;
	Sprite background;

	public TitleScreenModule(Game1 game)
	{
		this.game = game;
	}
```