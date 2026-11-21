Figure 11-34 shows a MenuStrip in which the programmer has typed Font, and beneath it, Large and Small. New boxes are available to the right of Font and beneath Small. Figure 11-35 shows that the programmer continued by entering Color and three choices beneath it.

![](bbox=[0.02, 0.2, 0.35, 0.42])

Figure 11-34 Form that contains MenuStrip with a few entries

> NOTE
> If possible, your menu selections should be single words. That way, a user will not mistakenly think that a menu item represents multiple items.

![](bbox=[0.02, 0.5, 0.35, 0.73])

Figure 11-35 Form that contains MenuStrip with more entries

> NOTE
> If you create each menu item with an ampersand (&) in front of a unique letter, then the user can press Alt and that letter to choose the menu choice, besides clicking it with the mouse.

When you double-click an entry in the MenuStrip, a Click() method is generated. For example, if you click Large in the menu shown in Figure 11-36, the method generated is largeToolStripMenuItem_Click (), as follows:

```
private void largeToolStripMenuItem_Click
    (object sender, EventArgs e)
{
}
```