When you double-click an entry in the MenuStrip, a Click() method is generated. For example, if you click Large under Font in a menu, the method generated is largeToolStripMenuItem_Click(), as follows:

```
private void largeToolStripMenuItem_Click
(object sender, EventArgs e)
{
}
```

As with all the other controls you have learned about, you can write any code statements you want within the method. For example, suppose a Label named helloLabel has been dragged onto the Form. If choosing the Large menu option should result in a larger font for the label, you might code the method as follows:

```
private void largeToolStripMenuItem_Click
(object sender, EventArgs e)
{
    helloLabel.Font = new Font("Courier New", 34);
}
```

With the addition of this method, the Form operates as shown in Figure 12-33. If the Label appears in a small font and the user clicks the Large menu option, the font changes.

![](bbox=[0.05, 0.5, 0.85, 0.71])

# Figure 12-33 Executing the MenuStripDemo program

You can work with the other menu items in this program in an exercise at the end of this chapter.

Users expect menu options to appear in conventional order. For example, users expect the far-left option on the main menu to be File, and they expect the Exit option to appear under File. Similarly, if an application contains a Help option, users expect to find it at the right side of the main menu. You should follow these conventions when designing your own main menus.

> Watch the video Using a MenuStrip.