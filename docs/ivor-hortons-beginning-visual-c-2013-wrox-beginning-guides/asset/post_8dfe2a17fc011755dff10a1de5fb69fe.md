

```cpp
CClientDC aDC (this);
OnPrepareDC(&aDC);        // Get origin adjusted
MoveElement(aDC, m_FirstPos); // Move element to original position
m_pSelected->reset();     // De-select element
GetDocument()->UpdateAllViews(nullptr); // Redraw all the views
}
}
```

You first create a CClientDC object for use in the MoveElement() function. You then call the MoveElement() function to move the currently selected element the distance from the current cursor position to the original cursor position that we saved in m_FirstPos. After the element has been repositioned, you just deselect the element and get all the views redrawn.

The last thing you must do is switch off move mode in the right-button-up handler so add it and implement it like this:

```cpp
void CSketcherView::OnRButtonUp(UINT nFlags, CPoint point)
{
if (m_MoveMode)
{
m_MoveMode = false;
}
else
CScrollView::OnRButtonUp(nFlags, point);
}
```

This switches move mode off if it is on. The default handler was calling the OnContextMenu() handler every time. Now the context menu gets displayed only when it is not move mode.

### Exercising the Application

Everything is now complete for the context pop-ups to work. If you build Sketcher, you can select the element type and color from the context menu when the cursor is not over an element. When it is over an element, you can move or delete that element using the other context menu.

### DEALING WITH MASKED ELEMENTS

There's still a limitation that you ought to overcome. If the element you want to move or delete is enclosed by the bounding rectangle of another element that is drawn earlier in sequence, you won't be able to highlight it because Sketcher always finds the older element first. The older element completely masks the element it encloses. This is a result of the sequence of elements in the list. You add new elements to the back so the elements are ordered in the list from oldest to newest. You could fix this by adding a Send to Back item to the context menu that would move an element to the end of the list.

Add a separator and a menu item to the element menu in the IDR_CONTEXT_MENU resource, as shown in Figure 15-4.

![](img/a15a882028969bf2beb78a417e3d0eec_783_0.png)

### FIGURE 15-4

The default ID will be ID_ELEMENT_SENDTOBACK, which is fine. You can try a different technique to add the message handler for the new item. You can add the handler for the item to the view class through the Properties window for the CSketchView class. It's best to handle it in the view because that's where you record the selected element. Select the Events toolbar button in the Properties window for the class and double-click the message ID ID_ELEMENT_SENDTOBACK. You'll then be able to select COMMAND and >>AddOnElementSendtoback in the right column. You can implement the handler as follows:

```cpp
void CSketchView::OnElementSendtoback()
{
    GetDocument()->MoveToBack(m_pSelected); // Move element to end of list
}
```

You'll get the document to do the work by passing the currently selected element pointer to a public function, SendToBack(), that you will implement in the CSketchDoc class. Add it to the class definition with a void return type and a parameter of type shared_ptr<CElement>. You can implement this function within the class definition as:

```cpp
void SendToBack(std::shared_ptr<CElement>& pElement)
{
    if(pElement)
    {
        m_Sketch.remove(pElement); // Remove the element from the list
        m_Sketch.push_back(pElement); // Put it back at the end of the list
    }
}
```

After checking that the parameter is not nullptr, you remove the element from the list by calling remove(). You add the smart pointer back at the end of the list, using the push_back() function.

With the element moved to the end of the list, it cannot mask any of the others because you search for an element to highlight from the beginning. You will always find one of the other elements first if the applicable enclosing rectangle contains the current cursor position. The Send to Back menu option can always resolve any element masking problem in the view, although you may have to apply it to more than one masking element.

### SUMMARY

You have improved the view capability in Sketcher in several ways. You've added scrolling to the views using the MFC class CScrollView, and you've introduced a pop-up at the cursor for moving and deleting elements. You have also implemented an element-highlighting feature to provide the user with feedback during the moving or deleting of elements.

### EXERCISES

- 1. Implement element highlighting so that the line type changes for the element under the cursor as well as the element color.
- 2. Change the Sketcher program so that it uses a vector container to store a sketch instead of a list.

### WHAT YOU LEARNED IN THIS CHAPTER

| TOPIC | CONCEPT |
| :--- | :--- |
| Windows coordinate systems | When you draw in a device context using the MFC, coordinates are in logical units that depend on the mapping mode set. Points in a window that are supplied along with Windows mouse messages are in client coordinates. The two coordinate systems are usually not the same. |
| Screen coordinates | Coordinates that define the position of the cursor are in screen coordinates that are measured in pixels relative to the upper-left corner of the screen. |
| Converting between coordinate systems | Functions to convert between client coordinates and logical coordinates are available in the CDC class. |
| Updating multiple views | To get multiple views updated when you change the document contents, you can call the UpdateAllViews() member of the document object. This causes the OnUpdate() member of each view object to be called. |
| Updating efficiently | You can pass information to the UpdateAllViews() function to indicate which area in the view needs to be redrawn. This makes redrawing the views faster. |
| Creating a context menu | You create a context menu as a menu resource. The resource can then be loaded into a CMenu object in the handler function for the context menu event. |
| Displaying a context menu | You can display a context menu at the cursor position in an MFC application in response to a right mouse button click by implementing the OnContextMenu() handler for a view. The menu is created as a normal pop-up at the cursor position. |

## 16

## Working with Dialogs and Controls

### WHAT YOU WILL LEARN IN THIS CHAPTER:

- How to create dialog resources
- How to add controls to a dialog
- The basic varieties of controls available
- How to create a dialog class to manage a dialog
- How to program the creation of a dialog box, and how to get information back from the controls in it
- What are modal and modeless dialogs
- How to implement and use direct data exchange and validation with controls
- How to implement view-scaling
- How to use the status bar in an application

### WROX.COM CODE DOWNLOADS FOR THIS CHAPTER

You can find the wrox.com code downloads for this chapter on the Download Code tab at www.wrox.com/go/beginningvisualc. The code is in the Chapter 16 download and individually named according to the names throughout the chapter.

### UNDERSTANDING DIALOGS

Of course, dialogs are not new to you. Most Windows programs of consequence use dialogs to manage some of their data input. You click a menu item and up pops a dialog with various controls that you use for entering information. Just about everything that appears in a dialog is a control.

A dialog is actually a window and each control in a dialog is also a specialized window. Come to think of it, an application window under Microsoft Windows is composed almost entirely of windows within windows.

You need two things to create and display a dialog in an MFC program: the physical appearance of the dialog, which you define as a resource, and a dialog class object that you use to manage the operation of the dialog and its controls. MFC provides the CDialog and CDialogEx classes for you to use once you have defined your dialog resource.

### UNDERSTANDING CONTROLS

Many different standard controls are available and in most cases there's flexibility to how they look and operate. Most of them fall into one of the categories shown in the following table.

| CONTROL TYPE | WHAT THEY DO |
|---|---|
| Static controls | These are used to provide titles or descriptive information. |
| Button controls | Buttons provide a single-click input mechanism. There are basically three flavors of button controls: simple push buttons, radio buttons (of which only one may be in a selected state at any one time), and checkboxes (of which several may be in a selected state at one time). |
| Scrollbars | You have already seen scrollbars in Sketcher. Scrollbars are typically used to scroll text or images, either horizontally or vertically, within another control. |
| List boxes | These present a list of choices from which one or more selections can be made. |
| Edit controls | An edit control allows text input or editing of text that is displayed by the control. |
| Combo boxes | Combo boxes present a list of choices from which you can select, combined with the option of entering text yourself. |

A control may or may not be associated with a class object. Static controls don't do anything directly, so an associated class object may seem superfluous; however, there's an MFC class, CStatic, that provides functions to enable you to alter the appearance of static controls. Button controls can also be handled by the dialog object in many cases, but again, MFC provides the CButton class for when you need a class object to manage a control. MFC also provides a full complement of classes to support the other controls. All controls are windows so the MFC classes for controls are all derived from CWnd.

