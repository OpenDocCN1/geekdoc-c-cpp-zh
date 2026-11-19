
to be called whenever the Delete Line menu item is clicked. In Figure 6.12, we have selected CMenuDrawView to keep this user interaction function in the view class (placing it in the document class is an alternative). The Function handler name box displays the default name OnEditUndo which can be changed if desired. We will accept the default name and the other settings by clicking the Add and Edit button. This closes the Event Handler Wizard window and moves directly to the new OnEditUndo function which has become a member function of the class CMenuDrawView. If you return to the Class View window, you can see that OnEditUndo has indeed been added to the class CMenuDrawView.

A click on the OnEditUndo member function in Class View will return you to the Edit window where you can see the simple template for the function as provided by the Wizard and ready for the insertion of your coding. Only three lines have been added to OnEditUndo as shown in Table 6.1. Line 05 obtains the current document pointer. Line 06 decrements the NumLines variable (and thus removes the last line in the drawing). Line 07 calls on UpdateAllViews so that the image is redrawn without the last line. Notice that repeatedly using the command Edit > Delete Line will remove the lines of the drawing one at a time and that the if statement in Line 06 prevents NumLines from falling below zero.

Table 6.1 Listing of OnEditUndo from MenuDrawView.cpp (Ver. 1.0)

```
01 /* This is the listing of OnEditUndo */
02 void CMenuDrawView::OnEditUndo()
03 {
04     // TODO: Add your command handler code here
05     CMenuDrawDoc* pDoc = GetDocument();
06     if (pDoc->NumLines!=0) { pDoc->NumLines--; }
07     pDoc->UpdateAllViews(NULL);
08 }
```

### 6.1.5 Including accelerator keys

You can build and execute the MenuDraw program including the revisions through Section 6.1.4 above and the code of Table 6.1. When you execute the program you will find that it allows you to draw lines with left and right clicks of the mouse button and when you want to delete the most recent line, clicking on **Edit > Delete Line** will remove it. If you use the shortcut keys Alt+E+D, you will also be able to remove a line without a mouse click. However, the Ctrl+R command advertised in the drop down menu item “Delete Line” will not yet work because we still have to insert it.

To insert this accelerator key, return to the Resource View window. Click on the accelerator “+” sign to expand it and then double click on IDR_MAINFRAME to see the display of the accelerator keys. As shown in Figure 6.13, the object IDs for various commands appear in the Edit window along with the accelerator keys provided by default. Notice that the familiar Ctrl+X for cut and Ctrl+V for paste are among those which appear. Also notice that ID_EDIT_UNDO appears with Ctrl+Z as a default accelerator. You can click on this line to highlight it and double click on the “Z” entry to pop-up a small edit box (as shown in Figure 6.13) where you can change the Z to R. There are a few options here including, for example, the use of the Alt key instead of the Ctrl key. However, simply changing the Z to an R is all that is necessary to provide our desired accelerator key of Ctrl+R (where “R” represents “Remove”).

![](img/38091df2d0fa8b61e4b8117934be7c84_226_0.png)

The accelerator key table in the Edit window of Figure 6.13 also includes another entry for ID_EDIT_UNDO showing the unadvertised accelerator key of Alt+Backspace. Any of the accelerator key lines can be easily edited by clicking on the individual lines and entries and making desired changes to the “Modifier” or the “key”. To illustrate this and to provide another convenient Delete Line accelerator we will edit the second entry for ID_EDIT_UNDO. Click on the accelerator table line ID_EDIT_UNDO indicating Alt+Backspace. On that line, click on the Alt and in the resulting box, replace the Alt by clicking on the empty line. Now click on VK_Back and in its box, scroll down to VK_Left and click on it. This second ID_EDIT_UNDO line should now show “none” and “VK_Left” (this is the left arrow key) as the entries.

At this point, a build and execute of MenuDraw should produce a completed program with a tidy menu bar and toolbar. When you operate the program you should be able to draw lines with right and left mouse clicks as before. You should also be able to delete lines by clicking on Edit > Delete Line, or by using the shortcut Alt+E+D, or by using the accelerator key Ctrl+R indicated in the menu, or by using the unadvertised left arrow key which also serves as an accelerator. The MenuDraw Version 1.0 project in the folder Chap6\MenuDraw contains all of the changes we have made here in Section 6.1. Notice that the only changes in actual C++ programming were in adding the OnEditUndo function of Table 6.1 to the view class and providing just three additional lines of code. The resource editing process is just very powerful. It plays an important role in programming and achieving the look and feel of a Windows program with Visual C++.

Table 6.2 Listing of CMenuDrawView from MenuDrawView.cpp (Ver. 2.0)

```
01 /* This is the listing of CMenuDrawView */
02 CMenuDrawView::CMenuDrawView()
03 //: m_LineStyle(T(""))
04 {
05 // TODO: add construction code here
06 m_LineStyle = "Solid";
07 m_SolidPen.CreatePen (PS_SOLID, 2, RGB(0,0,255));
08 m_DashedPen.CreatePen (PS_DASH, 1, RGB(0,0,255));
09 }
```

The project MenuDraw Version 2.0 contains this change and you will find it in the folder Chap6\2_MenuDraw. You can build and execute it to become familiar with Version 2. Draw several lines and then click on Line Style to see what it does. In the rest of this section we will start with the previous program MenuDraw Version 1.0 and revise it into MenuDraw 2.0.

The first step in revising Version 1 is to provide a dashed pen and a solid pen in the view class. To do this we create the CPen objects m_DashedPen and m_SolidPen as member variables of CMenuDrawView. We do it by right clicking on CMenuDrawView in the Class View window and selecting Add > Add Variable. The class name CPen is used for the variable type in both cases. Since we won't need m_BluePen any longer, it can be deleted. To do so, double click on m_BluePen in the Workspace window. This will take you to the line in the declaration of the class CMenuDrawView where m_BluePen is declared as a member variable. You can simply delete this line or use "/*" to comment it out. When you finish, notice that m_BluePen no longer appears as a member variable in the view class. You will also want to remove the statement initializing m_BluePen from the constructor function CMenuDrawView. In addition to adding the new pen objects, we will need to add one more member variable to the view class. This will define whether we are in dashed mode or solid mode. Let's call the new variable m_LineStyle and declare it as a CString variable type.

We initialize m_LineStyle, m_SolidPen and m_DashedPen in the view class constructor function CMenuDrawView as shown in Table 6.2. Here you can see that at line 03 we have commented out the default initialization of m_LineStyle and that line 06 defines the initial line style as “Solid”. Line 07 creates a solid blue pen two pixels wide and line 08 creates a blue pen for dashed lines. Note, incidentally, that the dashed pen style only permits a width of one pixel.

Table 6.3 Listing of OnDraw from MenuDrawView.cpp (Ver. 2.0)

```
/* This is the listing of OnDraw */
void CMenuDrawView::OnDraw(CDC* pDC)
{
    CMenuDrawDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc); if (!pDoc) return;
    // TODO: add draw code for native data here
    if (m_LineStyle == "Solid") pDC->SelectObject(&m_SolidPen);
    if (m_LineStyle == "Dashed") pDC->SelectObject(&m_DashedPen);
    for (int i=0; i < pDoc->NumLines; i++) {
        pDC->MoveTo(pDoc->PPoint[i][0]);
        pDC->LineTo(pDoc->PPoint[i][1]);
    }
}
```

With the solid and dashed pens both defined, we need to select the correct pen for drawing operations based on the status of m_LineStyle. Table 6.3 shows a listing of the revised OnDraw function where lines 07 and 08 select m_SolidPen or m_DashedPen for drawing based on m_LineStyle. The for loop of lines 09–12 then draws the stored line drawing in the normal way. Similarly, drawing also takes place in the mouse drawing function OnLButtonDown and the solid or dashed pen must be selected there based on m_LineStyle. Two lines equivalent to lines 07 and 08 of OnDraw (Table 6.3) have been inserted into OnLButtonDown to perform the selection. These can be seen in Table 6.4 for OnLButtonDown, once again at lines 07 and 08.

If you have been following along in this revision to create MenuDraw Version 2.0, you now have a program that will build and execute. However, it will only draw solid lines since we have not as yet made a provision to change line style by changing the value of m_LineStyle. We now introduce a function to toggle m_LineStyle which is activated by the menu bar item Line Style. First, we add Line Style to the menu bar by
