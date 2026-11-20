+   **Icon** A special type of bitmap file of maximum 32 x 32 size. Icon filenames have an .ico extension. We'll create icon files in Class 5

+   **Metafile** A file that stores an image as a collection of graphical objects (lines, circles, polygons) rather than pixels. Metafiles preserve an image more accurately than bitmaps when resized. Many graphics files available for download from the internet are metafiles. Metafile filenames have a .wmf extension.

+   **JPEG** JPEG (Joint Photographic Experts Group) is a compressed bitmap format which supports 8 and 24 bit color. It is popular on the Internet and is a common format for digital cameras. JPEG filenames have a .jpg extension.

+   **GIF** GIF (Graphic Interchange Format) is a compressed bitmap format originally developed by CompuServe. It supports up to 256 colors and is also popular on the Internet. GIF filenames have a .gif extension.

Setting the Image property in design mode requires a few steps. Let's do an example to illustrate the process. Start a new project and put a picture box control on the form. Mine looks like this:

![](bbox=[0.01, 0.425, 0.3, 0.63])

Graphics files used at design-time are saved as program **Resources**. Once these resources are established, they can be used to set the **Image** property. The process to follow is to display the **Properties** window for the picture box control and select the **Image** property. An ellipsis (...) will appear. Click the ellipsis. A **Select Resource** window will appear. Make sure the **Project resource file** radio button is selected and click the button marked **Import** - a file open window will appear. Move (as shown) to the **\LearnVCS\VCS Code\Class 5\Example 5-3** folder and you will see some sample files