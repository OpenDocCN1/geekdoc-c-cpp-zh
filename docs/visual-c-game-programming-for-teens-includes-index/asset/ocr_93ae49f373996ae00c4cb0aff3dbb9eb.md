```
}
switch (attackState)
{
    case AttackStates.ATTACK_NONE:
        break;

    case AttackStates.ATTACK_TRIGGER:
        if (target > 0)
        {
            text = "You are facing a " + monsters[target].Name +
                ". " + monsters[target].Description;
            showDialogue("Prepare to Attack", text, "ATTACK",
                "CANCEL");
        }

        if (dialogue.Selection == 1)
        {
            attackState = AttackStates.ATTACK_ATTACK;
            break;
        }

    case AttackStates.ATTACK_ATTACK:
        //calculate target's AC
        AC = monsters[target].DEX + DEF_ARMOR + DEF_SHIELD;

        //calculate chance to hit for PC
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
        {
```