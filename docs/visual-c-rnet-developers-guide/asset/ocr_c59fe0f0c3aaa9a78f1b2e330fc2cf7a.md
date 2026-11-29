```
return 0;
}
```

There are three main areas where you need to work with the toolbar code. The first creates the toolbar and then loads the IDR_FORMAT toolbar into it. If this procedure fails, you'll get a "fail to create" message before the application even starts. The second area defines the toolbar style. I used the default settings, which allow the user to resize and move the toolbar around. Tool tips will also appear when the mouse is rested over a button. The final section of code enables toolbar docking, defines where the user can dock the toolbar, and actually docks the toolbar we've created. At this point, your toolbar is visible; the user can move it around and can remove it from sight using the Close box.

Getting the menu command (View | Format Toolbar) to work is easy. Listing 2-11 shows the code you'll need to get this part of the program to work.

# Listing 2-11

```
void CMainFrame::OnViewFormattoolbar()
{
    CMenu*      poMenu;         // Create a pointer to the current
                                // menu.

    poMenu = GetMenu();         // Get the menu.

    // Determine if the View | Format Toolbar option is checked. If
    it
    // // is, then hide the format toolbar and uncheck the option.
    Otherwise,
    // display the toolbar and check the menu item.

    if (poMenu->GetMenuState(ID_VIEW_FORMATTOOLBAR, MF_CHECKED))
    {
        ShowControlBar(&m_wndToolBar2, FALSE, FALSE);
        poMenu->CheckMenuItem(ID_VIEW_FORMATTOOLBAR, MF_UNCHECKED);
    }
    else
    {
        ShowControlBar(&m_wndToolBar2, TRUE, FALSE);
        poMenu->CheckMenuItem(ID_VIEW_FORMATTOOLBAR, MF_CHECKED);
    }
}
```