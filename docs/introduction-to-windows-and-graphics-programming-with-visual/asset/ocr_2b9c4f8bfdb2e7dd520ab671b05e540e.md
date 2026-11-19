# Table 6.7 Listing of OnLinecolorRed from MenuDrawView.cpp (Ver. 3.0)

```
```cpp
/* This is the listing of OnLineColorRed #*/
void CMenuDrawView::OnLinecolorRed()
{
    // TODO: Add your command handler code here
    CMenuDrawDoc* pDoc = GetDocument();
    m_Color = RGB(255,0,0);
    ResetPens();
    pDoc->UpdateAllViews(NULL);
}
```
```

under the CMenuDrawView class, click on the new member function OnLinecolorRed to bring it into the Edit window. This is the function that will be executed each time that “Red” is clicked in the drop down menu. We need to reset m_Color whenever this happens and redefine the solid and dashed pens. The code shown in Table 6.7 will do this. Line 06 defines m_Color to correspond to the selected color red. Line 07 calls a function for resetting the colors of the solid and dashed pens which is described immediately below. And finally, line 08 redraws the window with the change in line color by calling UpdateAllViews.

The ResetPens function is shown in Table 6.8. It has been added as a member function of CMenuDrawView and makes use of the member variable m_Color as needed to reset the pen colors. Line 04 deletes the current solid pen and line 05 recreates the pen based on the current m_Color value. Lines 06 and 07 similarly update the dashed pen. The functions OnLinecolorGreen, OnLinecolorBlue and OnLinecolorBlack can now be completed in the same form as Table 6.7 but with values for

# Table 6.8 Listing of ResetPens from MenuDrawView.cpp (Ver. 3.0)

```
```cpp
/* This is the listing of ResetPens #*/
void CMenuDrawView::ResetPens(void)
{
    m_SolidPen.DeleteObject();
    m_SolidPen.CreatePen(PS_SOLID, 2, m_Color);
    m_DashedPen.DeleteObject();
    m_DashedPen.CreatePen(PS_DASH, 1, m_Color);
}
```
```