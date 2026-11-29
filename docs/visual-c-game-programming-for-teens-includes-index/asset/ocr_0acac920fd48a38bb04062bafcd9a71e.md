trivial affair meant only to demonstrate that it can be done. In the finished game, we will want to grant the player new attribute points (to STR, DEX, etc.) to reflect the fact that their new level makes them stronger. This function is just a stopgap for the time being to demonstrate experience and leveling, while a more permanent solution will be offered in the final chapter.

```
private void addExperience(int xp)
{
    hero.Experience += xp;
    if (hero.Experience > 200)
    {
        hero.Level += 1;
        hero.Experience -= 200;
    }
}
```

The Character class needs some new features to accommodate the requirements for gaining experience and leveling up the character.

```
private int p_experience;
public int Experience
{
    get { return p_experience; }
    set { p_experience = value; }
}
```

```
private int p_level;
public int Level
{
    get { return p_level; }
    set { p_level = value; }
}
```

We will also add a new Character.Alive property to make it easier to flag monsters as they are killed and prevent the code from updating those characters.

```
private bool p_alive;
public bool Alive
{
    get { return p_alive; }
    set { p_alive = value; }
}
```