The IDraw interface defines the following methods:

+   SetLocation This method enables you to specify the position as X and Y coordinates of the shape on the canvas.

+   Draw This method actually draws the shape on the canvas at the location specified by using the SetLocation method.

The IColor interface defines the following method:

+   SetColor This method lets you specify the color of the shape. When the shape is drawn on the canvas, it will appear in this color.

# Define the IDraw and IColor interfaces

+   1. Start Microsoft Visual Studio 2010 if it is not already running.

+   2. Open the Drawing project, located in the \Microsoft Press\Visual CSharp Step By Step\ Chapter 13\Drawing folder in your Documents folder.

The Drawing project is a WPF application. It contains a WPF form called DrawingPad. This form contains a canvas control called drawingCanvas. You will use this form and canvas to test your code.

+   3. On the Project menu, click Add New Item.

The Add New Item – Drawing dialog box appears.

+   4. In the left pane of the Add New Item – Drawing dialog box, click Visual C#. If you are using Visual Studio 2010 Professional or Visual Studio 2010 Standard, click Code. (Visual C# 2010 Express has fewer templates and does not break them up into groups in the same way that Visual Studio does.) In the middle pane, click the Interface template. In the Name text box, type IDraw.cs, and then click Add.

Visual Studio creates the IDraw.cs file and adds it to your project. The IDraw.cs file appears in the Code and Text Editor window. It should look like this:

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

namespace Drawing
{
    interface IDraw
    {
    }
}
```