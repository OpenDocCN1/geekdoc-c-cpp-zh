# Attack!

The doAttack() function handles a single round of combat. Well, technically, it's just one-half of a round since the NPC doesn't fight back yet. Study the calculations in this function to learn more about how the armor class, attack roll, and damage roll are related.

```
private void doAttack()
{
    const int DEF_ARMOR = 10;
    const int DEF_SHIELD = 0;
    const int WEAPON_DMG = 5;
    bool hit = false;
    bool critical = false;
    bool fail = false;
    int roll = 0;
    int AC = 0;
    int damage = 0;
    string text="";

    if (lattacking) return;

    //calculate target's AC
    AC = monsters[target].DEX + DEF_ARMOR + DEF_SHIELD;

    //roll a chance to hit for PC
    roll = game.Random(1, 20);
    text += "To-Hit Roll: " + roll.ToString();
    if (roll == 20)
    {
        //critical hit!
        hit = true;
        critical = true;
        text += " (CRITICAL!)\n";
    }
    else if (roll == 1)
    {
        fail = true;
        text += " (EPIC FAIL!)\n";
    }
    else
```