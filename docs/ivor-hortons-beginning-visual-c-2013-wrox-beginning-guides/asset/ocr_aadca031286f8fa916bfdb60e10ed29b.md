# Exercising the Context Menus

You have added all the code you need to make the context menus operate, so you can build and execute Sketcher to try them out. When you right-click the mouse a context menu will be displayed. If there are no elements under the cursor, the second context pop-up appears, enabling you to change the element type and color. These options work because they generate exactly the same messages as the main menu options for which you have already written handlers.

If there is an element under the cursor, the first context menu will appear with Move and Delete on it. It won't do anything at the moment, as you've yet to implement the handlers for the messages. Try right-button clicks outside the view window. Messages for these are not passed to the view window in your application, so the pop-up is not displayed.

# Highlighting Elements

Ideally, the user will want to know which element is under the cursor before right-clicking to get the context menu. When you intend to delete an element, you want to be sure which element you are operating on. If there are concentric circles displayed, only one will be selected but you won't know which. Equally, when you want to use the other context menu — to change the drawing color for example — you must be sure no element is under the cursor when you right-click the mouse, otherwise you'll get the Move/Delete menu displayed. To show which element is under the cursor, you need to highlight it in some way before a right-button click occurs.

You can change the Draw() member function for each element type to accommodate this. You can pass an extra argument to the Draw() function to indicate when the element should be highlighted. If you pass the address of the currently selected element that you save in the m_pSelected member of the view to the Draw() function for an element, you can pass it on to the CreatePen() function, which can compare it to this pointer to decide the color of the pen.

Highlighting will work in the same way for all element types, so let's take the CLine member as an example. You can add similar code to each of the classes for the other element types. Before you start changing CLine, you must first amend the definition of the base class CElement.

```
static const COLORREF SELECT_COLOR(RGB(255, 0, 180)); // Highlight color

class CElement : public CObject
{
protected:
    CPoint m_StartPoint;        // Element position
    int m_PenWidth;             // Pen width
    COLORREF m_Color;           // Color of an element
    CRect m_EnclosingRect;      // Rectangle enclosing an element

public:
    virtual ~CElement();
    // Virtual Draw operation
    virtual void Draw(CDC* pDC, std::shared_ptr<CElement> pElement=nullptr) {}
// Get the element enclosing rectangle
```