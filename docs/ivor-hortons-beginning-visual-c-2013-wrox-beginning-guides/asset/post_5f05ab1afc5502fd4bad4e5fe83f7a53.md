
```
if (m_pTempElement)
{
    CRect aRect (m_pTempElement->GetEnclosingRect()); // Get enclosing rectangle
    GetDocument()->AddElement(m_pTempElement); // Add element pointer to sketch

    CClientDC aDC (this); // Create a device context
    OnPrepareDC(aDC); // Get origin adjusted
    aDC.LPtoDP(&aRect); // Convert to client coordinates
    InvalidateRect(aRect); // Get the area redrawn
    m_pTempElement.reset(); // Reset pointer to nullptr
}
}
```

If you now compile and execute Sketcher with these modifications and are lucky enough not to have introduced any typos, it will work correctly, regardless of the scroller position. If you have a mouse wheel, you can scroll a view using that.

### Using MM_LOENGLISH Mapping Mode

The advantage of using the MM_LOENGLISH mapping mode is that it provides drawings in logical units of 0.01 inches, which ensures that the drawing size is the same on displays at different resolutions. This makes the application much more satisfactory from the user's point of view.

You can set the mapping mode in the call to SetScrollSizes() made from the OnInitialUpdate() function in the view class. You also need to specify the total drawing area: if you define it as 3,000 by 3,000, this provides a drawing area of 30 inches by 30 inches, which should be adequate. The default scroll distances for a line and a page are satisfactory, so you don't need to specify those. You can use the Class View to get to the OnInitialUpdate() function and then change it to the following:

```
void CSketcherView::OnInitialUpdate(void)
{
    CScrollView::OnInitialUpdate();

    CSize DocSize (3000,3000); // Document 30x30ins in MM_LOENGLISH
    SetScrollSizes(MM_LOENGLISH, DocSize); // Set mapping mode and document size
}
```

That's all you need to enable the view to work in MM_LOENGLISH. Note that you are not limited to setting the mapping mode once and for all. You can change the mapping mode in a device context at any time and draw different parts of a view using different mapping modes. A function, SetMapMode(), is used to do this, but I won't be going into this any further here. Whenever you create a CClientDC object for the view and call OnPrepareDC(), the device context that it owns has the mapping mode you've set in the OnInitialUpdate() function. That should do it for the program as it stands. If you build Sketcher, you should have scrolling working, with support for multiple views.

## DELETING AND MOVING ELEMENTS

Being able to delete shapes is a fundamental requirement in a drawing program. The document object already has the facility for deleting a sketch element but you still have to decide on the user interface mechanism for this. How are you going to select the element you want to delete? Of course, after you decide on a mechanism for selecting an element, this will apply equally well to selecting an element to move it. This suggests that you can treat moving and deleting elements as related problems. But first, let's consider how you might initiate move and delete operations in the user interface.

A neat way of providing these functions would be to have a context menu pop up at the cursor position when you click the right mouse button. You could then include Move and Delete as items on the menu. A pop-up menu that works like this is a very handy facility in lots of situations.

> NOTE Context menus are also referred to as pop-up menus or as shortcut menus.

How should the context menu work? The standard way is that the user moves the mouse over a particular element that is displayed and right-clicks it. This selects the element and pops up a menu containing a list of menu items offering actions that can be performed on that element. The element provides the context for the menu. Naturally, different elements can have different context menus. You have seen this in action in the IDE for Visual C++. When you right-click a class name in Class View, you get a menu that applies to the class, and that's different from the one you get if you right-click a filename in Solution Explorer. You have two contexts to consider in Sketcher. You could right-click with the mouse cursor over a sketch element, or you could right-click when there is no element under the cursor.

How can you implement this functionality in Sketcher? First you need to create one menu, one for when you have an element under the cursor and one for when you don't. You can check if there's an element under the cursor when the user clicks the right mouse button. If there is an element under the cursor, you can highlight it by changing its color so that the user knows exactly the element to which the context menu relates.

First, I'll explain how you can create and display a menu at the mouse cursor position in response to a right-click, then I'll discuss how you can implement the details of the move and delete operations.

## IMPLEMENTING A CONTEXT MENU

You need two menus for the context menu: one for when there is an element under the mouse cursor and another for when there isn't. Change to Resource View and expand the list of resources. Right-click the Menu folder to bring up a context menu — another demonstration of what you are now trying to create in the Sketcher application. Select Insert Menu to create a new menu resource. This has a default IDR_MENU1 assigned, but you can change this. Select the name of the new menu in the Resource View and display the Properties window for the resource by pressing Alt+Enter (this is a shortcut to the View ➤ Other Windows ➤ Properties Window menu item). You can then edit the resource ID in the Properties window by clicking the value for the ID. You could change it to something more suitable, such as IDR_CONTEXT_MENU, in the right column. Note that the name for a menu resource must start with IDR. Pressing the Enter key saves the new name.

The next step is to create a drop-down menu containing Move and Delete as menu items that will apply when an element is under the cursor. The other drop-down menu will contain menu items from the Element and Color menus to allow the current selections to be changed. You can enter a name for the new item on the menu bar in the Editor pane. This can have any old caption because it won't actually be seen by the user; the caption “element” will be OK. Now you can add the Move and Delete items to this menu. The default IDs of ID_ELEMENT_MOVE and ID_ELEMENT_DELETE will do fine, but you can change them if you want in the Properties window for each item.

Create a second drop-down menu with the menu name “no element”. Figure 15-3 shows how the element menu looks with the no element menu added.

![](img/a15a882028969bf2beb78a417e3d0eec_766_0.png)

The no element menu is going to contain menu items for the available element types and colors, identical to those on the Element and Color menus. The IDs you use for these items will be the same as the ones for the IDR_SketchTYPE menu items. The handler for a menu item is associated with the menu ID. Messages for menu items with the same ID will call the same handler, so the same handler will be called for a Line menu item regardless of whether the message originates from an item in the main Element menu or from the no element context menu.

There is a shortcut that saves you from having to re-create all these menu items. If you display the IDR_SketchTYPE menu and extend the Element menu, you can select all the menu items by clicking the first item and then clicking the last item while holding down the Shift key. You can then right-click the selection and select Copy from the pop-up or simply press Ctrl+C. If you then return to the IDR_CONTEXT_MENU and right-click the first item on the no element menu, you can insert the complete contents of the Element menu by selecting Paste from the pop-up or by pressing Ctrl+V. The copied menu items will have the same IDs as the originals. To insert a separator before you add the color menu items, right-click the empty menu item and select Insert Separator from the menu.
