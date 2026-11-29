```
```
it.sprite.Width, it.sprite.Height);
if (lootFlag)
{
    //collect gold or item
    if (it.item.Name == "gold" && it.item.Value > 0)
    {
        game.Hero.Gold += (int)it.item.Value;
        treasure.Remove(it);
        showDialogue("LOOT", it.item.Value.ToString() +
            " GOLD", "OK");
    }
    else
    {
        if (game.Inven.AddItem(it.item))
        {
            treasure.Remove(it);
            showDialogue("LOOT", it.item.Summary, "OK");
        }
        else
            showDialogue("OVERLOADED!", "You are overloaded" +
                " with too much stuff!", "OK");
    }
    //wait for user
    if (dialogue.Selection == 1)
    {
        lootFlag = false;
        dialogue.Selection = 0;
        break;
    }
}
//draw the monster sprite
it.sprite.Draw((int)relativePos.X, (int)relativePos.Y);
}
}
```
```