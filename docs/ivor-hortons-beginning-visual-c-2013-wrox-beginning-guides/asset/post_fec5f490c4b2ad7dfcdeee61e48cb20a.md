
A length of 100 is more than adequate for your needs. The variable that you have added here is automatically updated from the data entered into the control by the DDX mechanism. You can click Finish to create the variable in the CTextDialog class, and close the Add Member Variable wizard.

> NOTE As I said earlier, the DDX mechanism does not support strings of type std::string so you must use type CString here.

## Adding the Text Menu Item

Adding a new menu item should be easy by now. You just need to open the menu resource with the ID IDR_SKETCHTYPE in Resource View by double-clicking it, and add a new menu item, Text, to the Element menu. The default ID, ID_ELEMENT_TEXT, that appears in the Properties window for the item is fine, so you can leave that as it is. You can add a prompt to be displayed on the status bar corresponding to the menu item, and because you'll also want to add an additional toolbar button corresponding to this menu item, you can add a tooltip to the end of the prompt line, using \n to separate the prompt and the tooltip.

Don't forget the context menu. You can copy the menu item from IDR_SKETCHTYPE. Right-click the Text menu item and select Copy from the pop-up. Open the menu IDR_CONTEXT_MENU, right-click the empty item at the bottom of the non-empty menu, and select Paste. All you need to do then is drag the item to the appropriate position — above the separator — and save the resource file.

Add the toolbar button to the IDR_MAINFRAME toolbar and set its ID to the same as that for the menu item, ID_ELEMENT_TEXT. You can drag the new button so that it's positioned at the end of the block defining the other types of elements. When you've saved the resources, you can add an event handler for the new menu item.

You need a new type for CText elements so add a TEXT enumerator to the ElementType enum:

```
enum class ElementType(LINE, RECTANGLE, CIRCLE, CURVE, TEXT);
```

In the Class View pane, right-click CSketcherDoc and display its Properties window. Add a COMMAND handler for the event corresponding to the ID_ELEMENT_TEXT ID and add code to it as follows:

```
void CSketcherDoc::OnElementText()
{
    m_Element = ElementType::TEXT;
}
```

Only one line of code is necessary to set the element type in the document to ElementType::TEXT.

You also need to add a function to check the menu item if it is the current mode, so add an UPDATE_COMMAND_UI handler corresponding to the event for the ID_ELEMENT_TEXT ID, and implement the code for it as follows:

```
void CSketchDoc::OnUpdateElementText(CCmdUI* pCmdUI)
{
  // Set checked if the current element is text
  pCmdUI->SetCheck(m_Element == ElementType::TEXT);
}
```

This operates in the same way as the other Element menu items. Of course, you could also have added both of these handlers through the Class Wizard dialog that you display by selecting Class Wizard from the context menu in Class View.

Don't forget that the context menu needs updating too. Add code to the OnContextMenu() member of CSketchView to check the Text menu item. The next step is to define the CText class for an element of type TEXT.

## Defining a TEXT Element

You can derive the CText class from the CElement class as follows:

```
#pragma once
#include <memory>
#include "Element.h"

// Class defining a text element
class CText : public CElement
{
public:
  // Constructor for a text element
  CText(const CPoint& start, const CPoint& end,
        const CString& aString, COLORREF color);

  virtual void Draw(CDC* pDC,
                    std::shared_ptr<CElement> pElement=nullptr) override;
  virtual void Move(const CSize& aSize) override; // Move a text element
  virtual ~CText() {}

protected:
  CString m_String; // Text to be displayed
  CText() {}
};
```

I added this manually but I'll leave it to you to decide how you want to do it. This class definition declares the virtual Draw() and Move() functions, as the other element classes do. The data member m_String of type CString stores the text to be displayed.

The CText constructor declaration defines four parameters: the two points defining the rectangle in which the text is to be displayed, the string to be displayed, and the color. The pen width doesn't apply to text, because the appearance is determined by the font.

## Implementing the CText Class

You have three functions to implement for the CText class:

- The constructor for a CText object
- The virtual Draw() function to display it
- The virtual Move() function to support moving a text object by dragging it with the mouse

I added these directly to the Text.cpp file.

## The CText Constructor

The constructor for a CText object needs to initialize the class and base class data members:

```
// CText constructor
CText::CText( const CPoint& start, const CPoint& end,
              const CString& aString, COLORREF color ) :
              CElement( start, color )
{
  m_String = aString;                    // Store the string
  m_EnclosingRect = CRect( start, end);  // Rectangle enclosing the string
  m_EnclosingRect.NormalizeRect();
  m_EnclosingRect.InflateRect( m_PenWidth, m_PenWidth );
}
```

The base class constructor call stores the start point and the color and initializes the pen width to 1 by default. You calculate the rectangle that will enclose the string when it is displayed from the start and end points.

## Creating a Text Element

If the element type has been set to ElementType::TEXT, a text object should be created at the cursor position whenever you click the left mouse button and enter the text you want to display. You therefore need to display the dialog that permits text to be entered in the OnLButtonDown() handler, but only when the element type is ElementType::TEXT. Add the following code to this handler in the CSketchView class:

```
void CSketchView::OnLButtonDown( UINT nFlags, CPoint point )
{
  CClientDC aDC( this );                                    // Create a device context
  OnPrepareDC( aDC );                                       // Get origin adjusted
  aDC.DPtoLP( point );                                      // convert point to Logical
  CSketcherDoc* pDoc = GetDocument();                       // Get a document pointer

  if( m_MoveMode )
  { // In moving mode, so drop the element
    m_MoveMode = false;                                     // Kill move mode
    auto pElement( m_pSelected );                           // Store selected address
    m_pSelected.reset();                                    // De-select the element
    pDoc->UpdateAllViews(nullptr, 0, pElement.get()); // Redraw all the views
  }
  else if(pDoc->GetElementType() == ElementType::TEXT)
  {
      CTextDialog aDlg;
      if(aDlg.DoModal() == IDOK)
      {
          // Exit OK so create a text element
          CSize textExtent(aDC.GetOutputTextExtent(aDlg.m_TextString));
          textExtent.cx *= m_Scale;
          textExtent.cy *= m_Scale;
          std::shared_ptr<CElement> pTextElement
          {std::make_shared<CText>(point, point + textExtent, aDlg.m_TextString,
          static_cast<COLORREF>(pDoc->GetElementColor())) };
          pDoc->AddElement(pTextElement); // Add the element to the document
          pDoc->UpdateAllViews(nullptr, 0, pTextElement.get()); // Update all views
      }
  }
  else
  {
      m_FirstPoint = point; // Record the cursor position
      SetCapture(); // Capture subsequent mouse messages
  }
}
```

The code to be added is bolded. It creates a CTextDialog object and then opens the dialog using the DoModal() function call. The m_TextString member of aDlg is automatically set to the string entered in the edit box via the DDX mechanism, so you can use this data member to pass the string entered back to the CText constructor if the OK button was used to close the dialog. The color is obtained from the document using the GetElementColor() member that you have used previously.

You need to determine the corners of the rectangle that bounds the text in the client area of the view and this is a bit more complicated than with the geometric elements. The size of the rectangle that will enclose a string when you display it depends on the font used in the device context, as well as the number of characters in the string. You need the help of the device context object to figure this out. The GetOutputTextExtent() member of the CClientDC object, aDC, returns a CSize object that defines what the width and height of the string you pass as the argument will be. This is calculated using characters from the current font for the device context. The dimensions are in logical coordinates, which is just what you need. You store the CSize object that is returned in textExtent.

The drawing scale adds a further complication. The text will be drawn at a given font size that is not affected by the scale. If the current drawing scale is greater than one, you must adjust textExtent in the same proportion, otherwise the enclosing rectangle for the text will not be large enough at lower scales. You do this by multiplying the cx and cy members of textExtent by the scale.

The left-top corner of the rectangle enclosing the string will be point, which is already in logical coordinates. You get the right-bottom corner by adding the dimensions in textExtent to point.
