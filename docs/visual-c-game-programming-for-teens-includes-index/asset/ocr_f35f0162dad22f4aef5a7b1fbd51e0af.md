```
p_OldMouseBtn = p_mouseBtn;
p_mousePos = new Point(0, 0);
p_visible = false;
p_lastButton = -1;
CreateInventory();
CreateButtons();
}
```

```
public void CreateInventory()
{
    p_inventory = new Item[30];
    for (int n = 0; n < p_inventory.Length - 1; n++)
    {
        p_inventory[n] = new Item();
        p_inventory[n].Name = "";
    }
}
```

```
public bool AddItem(Item itm)
{
    for (int n = 0; n < 20; n++)
    {
        if (p_inventory[n].Name == "")
        {
            CopyInventoryItem(ref itm, ref p_inventory[n]);
            return true;
        }
    }
    return false;
}
```

```
public void CreateButtons()
{
    int rx=0, ry=0, rw=0, rh=0, index=0;
    //create inventory buttons
    p_buttons = new Button[30]
    for (int y = 0; y < 3; y++)
    {
        for (int x = 0; x < 7; x++)
```