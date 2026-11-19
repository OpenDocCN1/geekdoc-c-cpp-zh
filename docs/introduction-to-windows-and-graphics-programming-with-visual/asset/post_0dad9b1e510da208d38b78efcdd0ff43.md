
### Table 6.4 Listing of OnLButtonDown from MenuDrawView.cpp (Ver. 2.0)

```cpp
/* This is the listing of OnLButtonDown */
void CMenuDrawView::OnLButtonDown(UINT nFlags, CPoint point)
{
  // TODO: Add your message handler code here and/or call default
  CMenuDrawDoc* pDoc = GetDocument();
  CClientDC aDC(this);
  if (m_LineStyle == "Solid") { aDC.SelectObject(&m_SolidPen); }
  if (m_LineStyle == "Dashed") { aDC.SelectObject(&m_DashedPen); }
  int i = pDoc->NumLines;
  aDC.MoveTo(pDoc->FPoint[i]);
  aDC.LineTo(pDoc->FPoint[i]);
  pDoc->LPoint[i] = point;
  pDoc->FPoint[i+1] = point;
  pDoc->NumLines++;
  CView::OnLButtonDown(nFlags, point);
}
```

moving to the Resource View window in the workspace area and expanding the Menu item to find IDR_MAINFRAME. Double click on this to place the menu bar in the Edit window. Now click on and highlight the small rectangle “Type Here” next to Help on the menu bar in the Edit window. Type in “&Line Style” to provide Alt+L as a shortcut. Then right click on this new button to pop-up the options window and select Properties. The properties window should now be displayed in the form of Figure 6.14. Since we do not want the Line Style menu bar to produce its own pop-up menu, we look for the Popup line and change the True entry to False. Notice that the Caption line contains the text for the menu bar item as we entered it. Also notice that the Prompt entry contains the text that will appear on the status bar during program operation. We have entered the phrase “Toggles between solid and dashed lines” for the prompt. You can now close the Properties window.

The event handler function for the Line Style menu bar item is created by a right click on the Line Style item on the menu bar as shown in the Edit window. This is followed by a click on Add Event Handler in the resulting options menu. The Event Handler Wizard window

![](img/38091df2d0fa8b61e4b8117934be7c84_231_0.png)

### Figure 6.14 The “Line Style” Properties Window

appears similar to Figure 6.12 shown earlier. We should see the Command name ID_LINE_STYLE and we want a Message type of “Command” with CMenuDrawView highlighted in the Class list. We then accept the default event handler name of OnLinestyle by clicking on the Add and Edit button. The member function OnLinestyle has now been added to CMenuDrawView and is ready for editing.

In the Class View window of the workspace area, expand the view class CMenuDrawView to find OnLineStyle as a new member function. Click on it and it will appear in the Edit window ready for you to add code to the function. The coding is relatively simple, as you can see in Table 6.5, with four lines added to the default function. Lines 06 and 07 change m_LineStyle by toggling to the new mode and line 08 then updates the view (using UpdateAllViews for the document) in order to redraw the window with the changed line style. To put the menu bar in final order, return to Resource View in the Workspace window and bring the main menu bar into the Edit window. Click and drag the “Help” item

### Table 6.5 Listing of OnLineStyle from MenuDrawView.cpp (Ver. 2.0)

```cpp
/* This is the listing of OnLineStyle */
void CMenuDrawView::OnLinestyle()
{
    // TODO: Add your command handler code here
    CMenuDrawDoc* pDoc = GetDocument();
    if (m_LineStyle == "Solid") { m_LineStyle = "Dashed"; }
    else { m_LineStyle = "Solid"; }
    pDoc->UpdateAllViews(NULL);
}
```

over to the right of the Line Style item. When you lift the left button, the menu bar items will be reordered with “Help” moving to its normal position at the end of the menu bar list.

You can now build and execute your revised program or go directly to the project Chap62_MenuDraw to study its operation. Our new function OnLineStyle provides the ability to change the member variable m_LineStyle so that we can switch between a solid line presentation and a dashed line presentation with a click of the Line Style menu item. Notice that since this menu item does not produce a drop down menu, the shortcut key Alt+L directly produces a change in line style. Also, notice that the prompt appears in the status bar as soon as the Line Style menu item is clicked.

## 6.3 A Drop Down Menu for Color Selection (Version 3.0)

The next step in our tour of Windows tools is to add a Line Color item to the menu bar to be used for color selection. This new menu item is to produce a drop down menu in which the user can select the desired color for display of the line drawn image. The project MenuDraw 3.0 contains the completed coding and resource additions necessary for the added menu capability. It is located in the folder Chap63_MenuDraw and you can build and execute the program to try it out. For example, clicking on Line Color > Green will change the color of the lines in the display to green. In the discussion below, we will start with MenuDraw Version 2.0

![](img/38091df2d0fa8b61e4b8117934be7c84_233_0.png)

### Figure 6.15 Adding the COLORREF Variable to the View Class

and describe the process of revising it to include the Line Color menu bar item and the drop down menu of MenuDraw Version 3.0.

The first step in the revision process is to consider the change required in the view class member variables to be able to store the pen color information. The variable m_Color should be added to the class CMenuDrawView for this purpose and is of type COLORREF as shown in Figure 6.15. COLORREF is an MFC data type in a 32 bit format which contains red, green and blue color information. The MFC function RGB is available to conveniently specify color and when RGB is executed, it returns a result of type COLORREF. In order to initialize m_Color, we make use of the constructor function CMenuDrawView. The revised listing of CMenuDrawView is shown in Table 6.6. Line 06 sets the initial line style to solid (note that line 03 deactivates the default initialization). Line 07 initializes m_Color to blue by using the function RGB and then lines 08 and 09 initialize both the dashed pen and the solid pen by using m_Color as the color argument in the CreatePen function.

As in the previous version, this program uses the m_LineStyle variable to switch between solid and dashed lines. Clicking on the Line

### Table 6.6 Listing of CMenuDrawView from MenuDrawView.cpp (Ver. 3.0)

```cpp
/* This is the listing of CMenuDrawView */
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
