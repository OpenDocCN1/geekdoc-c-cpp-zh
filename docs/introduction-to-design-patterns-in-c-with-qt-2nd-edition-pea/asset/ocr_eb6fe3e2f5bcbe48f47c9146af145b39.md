QWidgets interact with their children in interesting ways. A widget that has no parent is called a **window**. If one widget is a parent of another widget, the boundaries of the child widget lie completely within the boundaries of the parent.¹ The contained child widget is displayed according to layout rules (Section 9.6 later in this chapter).

A QWidget can handle events by responding to messages from various entities in the window system (e.g., mouse, keyboard, timers, other processes, etc.). It can paint its own rectangular image on the screen. It can remove itself from the screen in a way that respects whatever else is on the screen at the moment.

A typical desktop GUI application can contain many (hundreds is not unusual) different QWidget-derived objects, deployed according to parent-child relationships and arranged according to the specifications of the applicable layouts.

QWidget is considered to be the simplest of all GUI classes because it is rendered as an empty box. The class itself, however, is quite complex, containing hundreds of functions. When you reuse QWidget and its subclasses, you stand on the shoulders of giants because every QWidget is built on top of layers of Qt code, which in turn are built on top of different layers of native widget libraries, depending on your platform (X11 in Linux, Cocoa on MacOS, and Win32 in Windows).

# 9.1 Widget Categories

Qt widgets can be categorized in a number of ways to make it easier to find classes you are likely to use. The more complex widgets may cross over into more than one category. This section provides a brief overview of some of the classes you are likely to use as you start GUI programming.

There are four categories of basic widgets. Button widgets, in “Windows style,” are shown in Figure 9.2.

![](bbox=[0.352, 0.711, 0.648, 0.819])

FIGURE 9.2 Buttons

> 'There are some exceptions to this rule. For example, a floating QDockWidget or QDialog can lie outside the boundaries of the parent widget but still be “in front” of it. Section 10.2 discusses QDocWidgets.