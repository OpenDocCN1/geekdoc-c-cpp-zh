![](bbox=[0.106, 0.103, 0.786, 0.497])

Figure 13.8
Items can be moved around in the inventory system!

# Inventory Class

The Inventory class does double duty as a container for the player's inventory and it produces the rendered output of the inventory screen that the player uses to manage his stuff. This is by far the largest class we've seen with quite a few lines of code! The inventory system has to keep track of the mouse position, highlighting buttons when the mouse moves over them, drawing the inventory and equipped items, and the player's stats. Whew, this class does a lot! The great thing about it is that all of the inventory buttons are positioned in code as rectangles, so if you want to redo the inventory/character screen, you can move the gear buttons around.

```
public class Inventory
{
    public struct Button
    {
```