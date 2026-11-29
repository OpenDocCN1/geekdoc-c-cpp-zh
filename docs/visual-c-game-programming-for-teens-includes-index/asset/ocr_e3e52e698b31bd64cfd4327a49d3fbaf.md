```
//character file properties:
private string p_name;
private string p_class;
private string p_race;
private string p_desc;
private int p_str;
private int p_dex;
private int p_sta;
private int p_int;
private int p_cha;
private int p_hitpoints;
private int p_dropGold1;
private int p_dropGold2;
private string p_walkFilename;
private Sprite p_walkSprite;
private Size p_walkSize;
private int p_walkColumns;
private string p_attackFilename;
private Sprite p_attackSprite;
private Size p_attackSize;
private int p_attackColumns;
private string p_dieFilename;
private Sprite p_dieSprite;
private Size p_dieSize;
private int p_dieColumns;
```

```
public Character(ref Game game)
{
    p_game = game;
    p_position = new PointF(0, 0);
    p_direction = 1;
    p_state = AnimationStates.Walking;
}
```

```
//initialize loadable properties
p_name = "";
p_class = "";
p_race = "";
p_desc = "";
p_str = 0;
p_dex = 0;
```