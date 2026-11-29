![](bbox=[0.106, 0.103, 0.783, 0.497])

Figure 13.2
Dropped items are highlighted as the player walks over them.

glance what the item can do for him. Figure 13.4 shows the message after picking up an item. Note that this is the item shown in the character editor file as a drop item!

Here is the doTreasure() function. Fortunately, there are a lot of code comments so you should be able to make out what each section of code does. Just remember that this function looks at *all* of the items in the treasure container (funny variable names, don't you think?). Another interesting aspect of this code is that it prevents the player from picking up any more items if inventory is full! How cool is that? And we're still at the prototype stage for this inventory thing.

```
private void doTreasure()
{
    PointF relativePos = new PointF(0,0);
    const int lootRadius = 40;
```