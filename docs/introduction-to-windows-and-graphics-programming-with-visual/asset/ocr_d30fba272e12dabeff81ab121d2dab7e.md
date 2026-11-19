# Table 6.6 Listing of CMenuDrawView from MenuDrawView.cpp (Ver. 3.0)

```
/* This is the listing of CMenuDrawView #/
CMenuDrawView::CMenuDrawView()
{
    // TODO: add construction code here

    m_LineStyle = "Solid";
    m_Color = RGB(0,0,255);
    m_SolidPen.CreatePen (PS_SOLID, 2, m_Color);
    m_DashedPen.CreatePen (PS_DASH, 1, m_Color);
}
```

Style menu item activates the function OnLineStyle which resets m_LineStyle. We will provide similar functions in a drop down color selection menu to reset m_Color and to define pens as necessary to change the drawing color. We begin by displaying Resource View in the workspace area (you can always find it by clicking on View > Resource View on the Visual Studio menu bar). Then, expand Menu and double click on IDR_MAINFRAME to place the project menu bar in the Edit window. Now click on the small “Type Here” rectangle at the right end of the menu bar to highlight it and enter Line &Color as seen in Figure 6.16. The ampersand is entered before the C in this case so that Alt+C will provide a shortcut (the L shortcut key has already been used for Line Style).

At this point, we will create the first of the drop down menu items. In Figure 6.16, the beginning of the drop down menu is indicated by the small “Type Here” rectangle below the Line Color menu item in the Edit window. Click on the small rectangle to highlight it, then enter &Red so that Alt+C+R furnishes a shortcut sequence. Now let’s take a look at the Properties windows. Open the Line Color Properties window by right clicking on Line Color and then selecting Properties in the options menu or by simply double clicking the Line Color box. In the Properties window, note the Caption entry of Line &Color which could be edited if desired. Also note that the command ID is not accessible since this menu bar item generates a drop down menu list. In this case, the command IDs