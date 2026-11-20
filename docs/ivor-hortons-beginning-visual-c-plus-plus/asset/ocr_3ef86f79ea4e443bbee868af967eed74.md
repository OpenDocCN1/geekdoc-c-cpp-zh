```
ClientToScreen(point);
OnContextMenu(this, point);
)
```

Now, the context menu gets displayed only when move mode is not in progress.

# Exercising the Application

Everything is now complete for the context pop-ups to work. If you build Sketcher, you can select the element type and color from one context menu, or if you are over an element, you can move that element or delete it from the other context menu.

# DEALING WITH MASKED ELEMENTS

There's still a limitation that you might want to get over. If the element you want to move or delete is enclosed by the rectangle of another element that is drawn after the element you want, you won't be able to highlight it because Sketcher always finds the outer element first. The outer element completely masks the element it encloses. This is a result of the sequence of elements in the list. You could fix this by adding a Send to Back item to the context menu that would move an element to the beginning of the list.

Add a separator and a menu item to the element drop-down in the IDR_ELEMENT_MENU resource, as shown in Figure 17-6.

![](bbox=[0.55, 0.4, 0.88, 0.53])

FIGURE 17-6

You can add a handler for the item to the view class through the Properties window for the CSketcherView class. It's best to handle it in the view because that's where you record the selected element. Select the Events toolbar button in the Properties window for the class and double-click the message ID ID_ELEMENT_SENDTOBACK. You'll then be able to select COMMAND below and <add:OnElementSendtoBack in the right column. You can implement the handler as follows:

```
void CSketcherView::OnElementSendtoBack()
{
    GetDocument()->SendToBack(m_pSelected); // Move element to start of list
}
```

You'll get the document to do the work by passing the currently selected element pointer to a public function, SendToBack(), that you implement in the CSketcherDoc class. Add it to the class definition with a void return type and a parameter of type CElement*. You can implement this function as follows:

```
void CSketcherDoc::SendToBack(CElement* pElement)
{
    if(pElement)
    {
```