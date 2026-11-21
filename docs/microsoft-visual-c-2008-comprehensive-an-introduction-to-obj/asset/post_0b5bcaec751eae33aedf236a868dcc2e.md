
Figure 11-34 shows a MenuStrip in which the programmer has typed Font, and beneath it, Large and Small. New boxes are available to the right of Font and beneath Small. Figure 11-35 shows that the programmer continued by entering Color and three choices beneath it.

![](img/eb7f478c8faf5839c481ed4df6f56c8b_530_0.png)

Figure 11-34 Form that contains MenuStrip with a few entries

> NOTE
> If possible, your menu selections should be single words. That way, a user will not mistakenly think that a menu item represents multiple items.

![](img/eb7f478c8faf5839c481ed4df6f56c8b_530_1.png)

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

As with all the other controls you have learned about, you can write any code statements you like within the method. For example, suppose a Label named helloLabel has been dragged onto the Form. If choosing the Large menu option should result in a larger font for the label, you might code the method as follows:

```
private void largeToolStripMenuItem_Click
(object sender, EventArgs e)
{
    helloLabel.Font = new Font("Courier New", 34);
}
```

With the addition of this method, the Form operates as shown in Figure 11-36. If the Label appears in a small font and the user clicks the Large menu option, the font changes.

![](img/eb7f478c8faf5839c481ed4df6f56c8b_531_0.png)

Figure 11-36 Executing the MenuStripDemo program

> NOTE
> You can work with the other menu items in this program in an exercise at the end of this chapter.

> TIP
> Users expect menu options to appear in conventional order. For example, users expect the far-left option on the main menu to be File, and they expect the Exit option to appear under File. Similarly, if an application contains a Help option, users expect to find it at the right side of the main menu. You should follow these conventions when designing your own main menus.

## T T F TWO TRUTHS AND A LIE: ADDING A MenuStrip TO A Form

- 1. When you click an item in a menu strip, the most common result is to initiate an action.
- 2. When you drag a MenuStrip Control object onto a Form using the Visual Studio IDE, the MenuStrip is added horizontally across the top of the Form, just below the title bar.
- 3. The default event for MenuStrip is Click ().

## USING OTHER Controls

If you examine the Visual Studio IDE or search through the Visual Studio documentation, you will find many other Controls that are not covered in this chapter. If you click Project on the main menu and click Add New Item, you can add extra Forms, Files, Controls, and other elements to your project. New controls and containers will be developed in the future, and you might even design new controls of your own. Still, all controls will contain properties and methods, and your solid foundation in C# will prepare you to use new controls effectively.

## YOU DO IT

## ADDING Labels TO A FORM AND CHANGING THEIR PROPERTIES

In the next steps, you will begin to create an application for Bailey's Bed and Breakfast. The main Form allows the user to select one of two suites and discover the amenities and price associated with each choice. You will start by placing two Labels on a Form and setting several of their properties.

To create a Form with Labels:

- 1. Open Microsoft Visual Studio. You might be able to use a desktop shortcut, or you might click the Start button, point to All Programs, and click the version of C# you have installed (for example, Microsoft Visual C# Express Edition).
- 2. Click File on the menu bar and click New Project. A New Project window appears. In the window under Templates, click Windows Forms Application. Near the bottom of the New Project window, click in the Name text box and replace the default name with BedAndBreakfast. See Figure 11-37.

![](img/eb7f478c8faf5839c481ed4df6f56c8b_532_0.png)

Figure 11-37 The New Project window for the BedAndBreakfast application

> NOTE
> The screen images in the next steps reflect the typical Visual Studio environment. Based on options you selected in Visual Studio, your screen might look different.

- 3. Click OK. The design screen appears. The blank Form in the center of the screen has an empty title bar. Click the Form. The lower-right corner of the screen contains a Properties window that lists the Form's properties. (If you do not see the Properties window, you can click View on the main menu and then click Properties Window. Another option is to press Ctrl+W, followed by P.)
- 4. In the Properties list, click the Name property and change the Name of the Form to BaileysForm. Click the Text property and change it to Bailey's Bed and Breakfast. Press Enter; the title of the Form in the center of the screen changes to Bailey's Bed and Breakfast. (See Figure 11-38.)

![](img/eb7f478c8faf5839c481ed4df6f56c8b_533_0.png)

Figure 11-38 Form with revised Text property

- 5. On the left side of the design screen, the Toolbox contains a list of components that can be added to a Form, including Buttons, CheckBoxes, Labels, and many others. Click Label and drag a Label onto the Form. When you release your mouse button, the Label appears on the Form and contains the default text "label1". On the right side of the screen under Properties, make sure the list box shows that you are viewing the properties for label1. If not, click label1 on the Form on the design screen.

> NOTE If you do not see the Toolbox, click the Toolbox tab at the left side of the screen and pin it to the screen by clicking the pushpin. Alternatively, you can select View from the main menu and then click Toolbox.

- 6. Change the Name of label1 to welcomeLabel and change the Text property to Welcome to Bailey's, then press Enter; the text of the Label on the Form changes. Drag and resize the Label so it is close to the position of the Label in Figure 11-39. (If you prefer to set the Label's Location property manually in the Properties list, the Location should be 60, 30.)

![](img/eb7f478c8faf5839c481ed4df6f56c8b_534_0.png)

Figure 11-39 A Label placed on the Form in the BedAndBreakfast project

- 7. Make sure the Properties list still shows the properties for welcomeLabel; if not, click the Label on the design screen. Locate the Font property in the Properties list. Currently, it lists the default font: Microsoft Sans Serif, 8.25 pt. Notice the ellipsis (three dots) at the right of the Font property name. (You might have to click in the Property to see the button.) Click the ellipsis to display the Font dialog box. Make selections to change the font to Microsoft Sans Serif, 18 point, and Italic. Click OK. When you enlarge the Font for the Label, it is too close to the right edge of the Form. Drag it to change its Location property to approximately 30, 25, or type the new Location value in the Properties window.
- 8. Drag a second Label onto the Form beneath the first one, and then set its Name property to rateLabel and its Text property to Check our rates. Change its Location to approximately 80, 80 and its Font to Microsoft Sans Serif, 12 point, Regular.
- 9. Save the project using one of the following methods: Click File on the menu bar and then click Save All, click the Save All button (which resembles a stack of diskettes), or press Ctrl+Shift+S. The project name (BedAndBreakfast) should already appear in the dialog box. You can browse for the location where you want to save the project. For example, you can choose the Chapter.11 folder on your Student Disk.
- 10. Click Debug on the menu bar and then click Start Without Debugging, or press Ctrl+F5. The Form appears, as shown in Figure 11-40.
