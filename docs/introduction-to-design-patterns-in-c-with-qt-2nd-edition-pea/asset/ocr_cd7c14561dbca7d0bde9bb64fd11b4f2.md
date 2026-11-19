There are three Qt classes that facilitate the handling of images.

+   • QImage—Designed for off-screen manipulation, input and output operations, and direct pixel access
+   • QPixmap—Designed and optimized for drawing on the screen. Used only in the main thread
+   • QIcon—Designed for being cached in video memory and being used frequently, only in the main thread
+   • QPicture—Stores drawing operations rather than the actual bitmap image

In libcards2, each QImage is constructed in advance from a resource and added to CardPics for quick access with the get() function.

# 9.6 Layout of Widgets

A widget can be popped up on the screen, like a dialog, or it can be made a part of a larger window. Whenever you must want to arrange smaller widgets inside larger ones, you must use layouts. A layout is an object that belongs to (i.e., is a child of) exactly one widget. Its sole responsibility is to organize the space occupied by its owner's child widgets.

Although each widget has a setGeometry() function that enables you to set its size and position, absolute sizing and positioning are rarely used in a windowing application because they impose an undesirable rigidity on the design. Proportional resizing, splitters, scrollbars when needed, and flexible arrangement of visual space are achieved quite naturally through the use of layouts.

The process of specifying the way that your widgets display on the screen consists of dividing the screen into regions, each controlled by a QLayout. Layouts can arrange their widgets

+   • Vertically (QVBoxLayout)
+   • Horizontally (QHBoxLayout)
+   • In a grid (QGridLayout)
+   • In a form (QFormLayout)
+   • In a stack where only one widget is visible at any time (QStackedLayout)