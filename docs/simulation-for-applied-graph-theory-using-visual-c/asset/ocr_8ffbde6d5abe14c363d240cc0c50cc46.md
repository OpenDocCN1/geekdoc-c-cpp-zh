![](bbox=[0.26, 0.11, 0.73, 0.39])

**FIGURE 2.4** RGB color scheme in Windows.

by setting r = g = b in RGB(r, g, b), which corresponds to a position along the diagonal line from (0, 0, 0) to (255, 255, 255) in the hypercube.

In Windows, a graphical object is formed from a rectangular composition of pixels of varying intensity. Each pixel displayed in Windows is represented by a string consisting of 24 bits of binary digits that is represented in the MFC by RGB(). The first 8 bits in the string starting from the right form the red component. This is followed by 8 bits of green in the middle and the remaining bits make up blue. The alignment of a set of pixels in a rectangle makes up an image, a graphical object, and a text character. One unit of the graphical object is represented by 24 bits of data, so there are a total of 224 or 16,777,216 color combinations possible for supporting various graphical output requirements.

Figure 2.5 shows a pixel in the shaded square having its value defined as RGB(217, 75, 154) represented as a 24-bit string. The string is arranged with the red argument occupying the eight right-most bits, while the green argument is in the middle and blue in the eight left-most bits. The figure also shows the corresponding values in binary: 11011001 for 217, 01001011 for 75 and 10011010 for 154. With this arrangement, the value returned by RGB(217, 75, 154) is one long string of the 24-bit binary number 100110100100101111011001.

# ## 2.2.3 Device Context

Device context is a Windows data structure that defines the drawing attributes of a device object for producing the output. The objects in Windows include a pen for drawing a line, a brush for spraying a region with a color, a bitmap for copying parts of the window, a region for clipping, and a path for drawing or painting. Device context provides a device-independent approach to creating text and graphics in Windows. This capability is inherited by referencing to GDI every time when accessing the Windows resources. For example, to use a red pen for drawing a line the application must create the pen and select the object beforehand; otherwise, the default color, which is black,