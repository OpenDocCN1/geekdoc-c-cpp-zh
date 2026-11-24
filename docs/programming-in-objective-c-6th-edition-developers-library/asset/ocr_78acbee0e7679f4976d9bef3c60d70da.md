# 20. Introduction to Cocoa and Cocoa Touch

Throughout this book, you developed programs that had a simple user interface. You relied on the `NSLog` routine to display your output in the form of simple lines of text. However, as useful as this routine is, it is very limited in its capabilities. Certainly, other programs you use on the Mac or iPhone aren’t as unfriendly. In fact, the Mac’s reputation is based on its user-friendly dialogs and ease of use. Lucky for you, this is where Xcode and its built-in user interface design tool come to the rescue. Not only does this combination offer a powerful environment for program development, consisting of editing and debugging tools, and convenient access to online documentation, but it also provides an environment for easily developing sophisticated graphical user interfaces (GUIs).

The frameworks that provide the support for your Mac OS X applications to provide a rich user experience are called Cocoa, which actually consists of three frameworks: the Foundation framework, with which you are already familiar; the Core Data framework, for easily storing and managing data that is database driven; and the Application Kit (AppKit) framework. This last framework provides the classes associated with windows, buttons, lists, and so on.

# Framework Layers

A diagram is often used to illustrate the different layers that separate the application at the topmost level from the underlying hardware. Figure 20.1 depicts one such representation.

![](bbox=[0.28, 0.455, 0.72, 0.855])

Figure 20.1 The application hierarchy

The kernel provides the low-level communication to the hardware in the form of device drivers. It manages the system’s resources, which includes scheduling programs for execution, managing memory and power, and performing basic I/O operations.

As its name implies, Core Services provides support at a lower or “core” level than that provided in