for the application frame window, CTextEditorDoc for the document, and CTextEditorView for the view. You also have a CAboutDlg class that defines objects that support the dialog box that appears when you select the menu item Help ➝ About in the application. If you select Global Functions and Variables, you'll see that it contains three items, as in Figure 12-10.

![](bbox=[0.6, 0.1, 0.88, 0.38])

FIGURE 12-10

The application object, theApp, appears twice because there is an extern statement for the app in TextEditor.h and a definition for it in TextEditor.cpp. If you double-click either of the appearances of the app, it will take you to the corresponding statement. indicators is an array of four IDs for items that appear in the status bar: a separator, caps lock status, num lock status, and scroll lock status.

To view the code for a class definition double-click the class name in Class View. Similarly, to view the code for a member function, double-click the function name. Note that you can drag the edges of any of the panes in an IDE window to view its contents or your code more easily. You can hide or show the set of panes by clicking the close button at the right end of the pane title bar.

# The Class Definitions

I won't go into the application classes in complete detail here — you'll just get a feel for how they look and I'll highlight a few important aspects. The precise content of each class that is generated depends on the options you select when creating the project. If you double-click the name of a class in the Class View, the code defining the class is displayed.

# The Application Class

Take a look at the application class, CTextEditorApp, first. The definition for this class is shown here:

```
// TextEditor.h : main header file for the TextEditor application
//
#pragma once

#ifndef __AFXWIN_H__
#error "include 'stdafx.h' before including this file for PCH"
#endif

#include "resource.h"       // main symbols


// CTextEditorApp:
// See TextEditor.cpp for the implementation of this class
```