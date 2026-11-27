| Argument | Description |
| :--- | :--- |
| HORZRES | Width of the display in pixels |
| VERTRES | Height of the display in pixels |
| HORZSIZE | Width of the physical display in millimeters (mm) |
| VERTSIZE | Height of the physical display in millimeters (mm) |
| LOGPIXELSX | Number of pixels per logical inch along the display width |
| LOGPIXELSY | Number of pixels per logical inch along the display height |

Source: Microsoft Developer Network Library Visual Studio 6.0, Microsoft® Visual Studio™ 6.0 Development System, Microsoft Corporation, 1998.

| Argument | IsPrinting() = TRUE, Printer Device | IsPrinting() = FALSE, Screen Device |
| :--- | :--- | :--- |
| HORZRES | 4760 pixels | 1280 pixels |
| VERTRES | 6779 pixels | 1024 pixels |
| HORZSIZE | 202 mm | 375 mm |
| VERTSIZE | 287 mm | 300 mm |
| LOGPIXELSX | 600 pixels/in. | 96 pixels/in. |
| LOGPIXELSY | 600 pixels/in. | 96 pixels/in. |

different values will be returned corresponding to the device context being passed, as shown in Table 27.4; when IsPrinting() is TRUE or FALSE, the printer device context or screen device context is used, respectively. These values can then be used for scaling and setting the viewport origin (SetViewportOrg()) such that upon printing, the correct diagram scale is used and page is printed.

# 27.4 AUGMENTING THE CDiagramEngView OnBeginPrinting() FUNCTION

The OnBeginPrinting() function may be used to set the maximum number of pages to be printed once the printing device is known. This involves determining the page height, h (mm), of the printer device using the VERTSIZE argument in the GetDeviceCaps() function call upon printing and the extreme (x_e, y_e) coordinates of the drawing that appears on the client window converted into the common millimeter measurement, and drawing the latter by the former, i.e., y/h. If the diagram drawn on the screen is wider than the screen width, then the page width, w (mm), of the printer device should also be obtained using the HORZSIZE argument in the call to GetDeviceCaps(); the number of pages in width is then x/w. However, since integer arguments are being used, an extra page is to be added for both the vertical and horizontal ranges. Hence, the total number of pages, n, to be printed is then

n = (x_e / w + 1) (y_e / h + 1) (27.2)