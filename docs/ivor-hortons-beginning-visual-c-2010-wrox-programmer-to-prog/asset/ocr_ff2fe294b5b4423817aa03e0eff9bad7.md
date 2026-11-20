```
else
{
    // We are not creating an element, so select an element
    CSketcherDoc* pDoc=GetDocument();
    m_pSelected = pDoc->FindElement(point); // Get a pointer to the document
    // Set selected element
}
```

The new code is very simple and is executed only when we are not creating a new element. The `else` clause in the `if` statement calls the `FindElement()` function for the document object that you'll add shortly and stores the element address that is returned in `m_pSelected`. The `FindElement()` function has to search the document for the first element that has a bounding rectangle that encloses `point`. You can add `FindElement()` to the document class as a public member and implement it like this:

```
// Finds the element under the point
CElement* CSketcherDoc::FindElement(const CPoint& point)const
{
    for(auto rIter = m_ElementList.rbegin(); rIter != m_ElementList.rend(); ++rIter)
    {
        if((*rIter)->GetBoundRect().PtInRect(point))
            return *rIter;
    }
    return nullptr;
}
```

You use a reverse-iterator to search the list from the end, which means the most recently created and, therefore, last-drawn element will be found first. The `PtInRect()` member of the `CRect` class returns `TRUE` if the point you pass as the argument lies within the rectangle, and `FALSE` otherwise. Here, you use this function to test whether or not the point lies within any bounding rectangle for an element in the sketch. The address of the first element for which this is true is returned. If no element in the sketch is found, the loop will end and `nullptr` will be returned. The code is now in a state where you can test the context menus.

# Exercising the Pop-Ups

You have added all the code you need to make the pop-ups operate, so you can build and execute Sketcher to try it out. When you right-click the mouse, or press Shift+F10, a context menu will be displayed. If there are no elements under the cursor, the second context pop-up appears, enabling you to change the element type and color. These options work because they generate exactly the same messages as the main menu options, and because you have already written handlers for them.

If there is an element under the cursor, the first context menu will appear with Move and Delete on it. It won't do anything at the moment, as you've yet to implement the handlers for the messages it generates. Try right-button clicks outside the view window. Messages for these are not passed to the document view window in your application, so the pop-up is not displayed.

# Highlighting Elements

Ideally, the user will want to know which element is under the cursor *before* right-clicking to get the context menu. When you want to delete an element, you want to know which element you are