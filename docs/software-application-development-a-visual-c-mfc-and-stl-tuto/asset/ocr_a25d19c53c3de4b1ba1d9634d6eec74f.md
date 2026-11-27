print/print preview-centric functions: OnBeginPrinting(), OnPrepareDC(), and OnDraw(). In addition, a new function, DetermineDiagramCoordinateExtrema(), is added here to obtain the extreme x and y Cartesian coordinates of points of the drawn model, which are then used to set the maximum page number (SetMaxPage()) for printing purposes. The following sections cover all material to implement the correct printing and print preview functionality: (1) Mapping Modes, (2) OnBeginPrinting(), (3) OnPrepareDC(), and (4) Augmenting OnDraw().

# 27.3 MAPPING MODES

The mapping mode, according to Ref. [3], defines the unit of measure used to transform page-space units into device-space units and also defines the orientation of the device's x and y axes. The mapping mode of the specified device context is set using the SetMapMode() function. Two coordinate systems are often used in the discussion of the transformation of document-related information to the device context: the logical coordinate system may be thought of as that of the document and the device coordinate system as that of the device context, e.g., the screen or printer. The various mapping modes that may be used are shown in Table 27.2, where one logical unit is transformed into the stated device scale.

For example, the default mapping mode is MM_TEXT and maps one unit to one device pixel. So if a rectangle of 200 logical units square is to be drawn, it would appear as 200 device pixels square on the screen. Further, if there are 96 pixels/in. on screen, then a 200 device pixels square would appear as a 2.08-in. square on screen. If the MM_LOENGLISH mapping mode is selected, then one unit is mapped to 0.01 in. So if a 200 logical units square is desired, this would appear as a 2-in. square on screen.

The DiagramEng application makes use of many MFC-provided functions, in particular for drawing diagram entities on the screen, e.g., those used to draw lines/connections and rectangles/blocks, and the default MM_TEXT mapping mode is consistent with the inherent drawing functionality and uses x and y axes that increase to the right and downward, respectively. However, for printing and print preview, since the printer device has a higher resolution than that of the screen, an alternative user-defined mapping mode is required to set both the scale of the transformation and the positive directions of the x and y coordinates. Here, the MM_ISOTROPIC mapping mode is used since it is the only mapping mode that allows the developer to preserve the directions of positive increase of the coordinate system consistent with the inherent MFC functions already in use; all that needs to be added is the scale of the transformation of the diagram before printing.

| Mapping Mode | Details |
| :--- | :--- |
| MM_ANISOTROPIC | Unit: application-specified (x, y) axes increase is application-specified |
| MM_HIENGLISH | Unit: 0.001 inch (x, y) axes increase (right, up) |
| MM_HIMETRIC | Unit: 0.01 millimeter (x, y) axes increase (right, up) |
| MM_ISOTROPIC | Unit: application-specified (x, y) axes increase is application-specified |
| MM_LOENGLISH | Unit: 0.01 inch (x, y) axes increase (right, up) |
| MM_LOMETRIC | Unit: 0.1 millimeter (x, y) axes increase (right, up) |
| MM_TEXT | Unit: device pixel (x, y) axes increase (right, down) |
| MM_TWIPS | Unit: 1/1440 inch (x, y) axes increase (right, up) |

Source: Microsoft Developer Network Library Visual Studio 6.0, Microsoft® Visual Studio™ 6.0 Development System, Microsoft Corporation, 1998.