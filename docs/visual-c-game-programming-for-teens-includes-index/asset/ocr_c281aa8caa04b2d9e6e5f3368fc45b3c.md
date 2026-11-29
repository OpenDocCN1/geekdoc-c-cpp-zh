```
dstItem.DEX = srcItem.DEX;
dstItem.CHA = srcItem.CHA;
dstItem.STA = srcItem.STA;
dstItem.INT = srcItem.INT;
}
}
```

# Player Class

The Player class is a bit of a pushover at this point, because we’re getting a bit ahead of ourselves delving into the player’s game state data for just the Looting demo project, but I wanted to at least show you what’s in the class at this early stage since it’s in the project. The only thing here is the Gold property. In the final chapter, this class will be responsible for keeping track of all the player’s information, and for saving and loading the game.

```
public class Player : Character
{
	private int p_gold;

	public Player(ref Game game) : base(ref game)
	{
		p_gold = 0;
	}

	public int Gold
	{
		get ( return p_gold; )
		set ( p_gold = value; )
	}

	public override string ToString()
	{
		return base.Name;
	}

	public void LoadGame(string filename) { }
	public void SaveGame(string filename) { }
}
```