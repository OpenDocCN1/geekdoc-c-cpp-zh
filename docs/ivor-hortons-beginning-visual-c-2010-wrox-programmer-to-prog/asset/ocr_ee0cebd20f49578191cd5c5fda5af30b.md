```
// TODO: Add your command update UI handler code here
```

```
}
```

The argument passed to the handler is a pointer to an object of the `CCmdUI` class type. This is an MFC class that is used only with update handlers, but it applies to toolbar buttons as well as menu items. The pointer points to an object that identifies the item that originated the update message, so you use this to operate on the item to update how it appears before it is displayed. The `CCmdUI` class has five member functions that act on user interface items. The operations that each of these provides are as follows:

| FUNCTION | DESCRIPTION |
| :--- | :--- |
| ContinueRouting() | Passes the message on to the next priority handler. |
| Enable() | Enables or disables the relevant interface item. |
| SetCheck() | Sets a checkmark for the relevant interface item. |
| SetRadio() | Sets a button in a radio group on or off. |
| SetText() | Sets the text for the relevant interface item. |

We'll use the third function, `SetCheck()`, as that seems to do what we want. The function is declared in the `CCmdUI` class as:

```
virtual void SetCheck(int nCheck = 1);
```

This function sets a menu item as checked if you pass 1 as the argument, and sets it as unchecked if you pass 0 as the argument. The parameter has a default value of 1, so if you just want to set a checkmark for a menu item regardless, you can call this function without specifying an argument.

In our case, you want to set a menu item as checked if it corresponds with the current color. You can, therefore, write the update handler for `OnUpdateColorBlack()` as:

```
void CSketcherDoc::OnUpdateColorBlack(CCmdUI* pCmdUI)
{
    // Set menu item Checked if the current color is black
    pCmdUI->SetCheck(m_Color==BLACK);
}
```

The statement you have added calls the `SetCheck()` function for the Color => Black menu item, and the argument expression `m_Color==BLACK` results in `true` if `m_Color` is `BLACK`, or `false` otherwise. The effect, therefore, is to check the menu item only if the current color stored in `m_Color` is `BLACK`, which is precisely what you want. You can implement the update handlers for the other Color pop-up menu items in the same way; just choose the appropriate `COLORREF` constant in the argument to `SetCheck()`.