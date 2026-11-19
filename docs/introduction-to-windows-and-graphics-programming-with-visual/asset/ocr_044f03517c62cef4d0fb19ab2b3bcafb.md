window closes. And line 10 of the if statement sets the new m_Width value to the value of m_WidthDialog from the Edit box. With this new line width, lines 12 and 13 recreate the solid pen with the new width and line 14 updates the drawing.

There is one last thing to do before building and executing. The Application Wizard has created a special header file for the class CLineWidthDialog. It is located in LineWidthDialog.h and must be available for the function OnLinedialogLinewidth. This is assured by adding the statement

```
#include "LineWidthDialog.h"
```

near the top of the file MenuDrawView.cpp and after the other include statements. If you build and execute after this adjustment, the executing program will allow you to change line width by clicking on LineDialog > LineWidth and entering the desired value for line width. In case you

![](bbox=[0.1, 0.52, 0.88, 0.85])

Figure 6.30 The MenuDraw Window with a Line Width of 10 Pixels