it is possible to improve them in a significant way by doing so. In the implementation of Scala that we are using, this means that there is a dependence on the Java GUI libraries.

When Java was originally released, there was one GUI library called the Abstract Windowing Toolkit, AWT. The AWT library makes direct calls to the operating system or windowing environment for building elements of the GUI. This gave the AWT a significant benefit in speed. However, it also provided a significant limitation. Due to the cross-platform nature of Java, they only included elements in the AWT that were present on virtually all platforms. They are the most fundamental parts of GUI construction like windows, buttons, text boxes, etc. These elements were drawn by the underlying platform and always looked like the underlying platform.

Both the restriction in appearance and the limited number of component types led to the creation of a second GUI library for the Java standard. This second library was called Swing and it was a “pure” Java library. That means that all the code in Swing was written in Java. It uses calls to AWT to make things happen, but does not directly call anything that is not in Java itself. The Swing library includes a lot of different GUI elements that are more powerful and flexible than what was provided in AWT. It also includes the ability to have elements of the GUI rendered in different ways so they do not have to look just like the underlying system. Originally this flexibility came at a significant cost in speed. Over time various optimizations have been made and now Swing runs perfectly fine assuming the programmer does not do anything silly to slow it down.

Scala has its own library that is a wrapper around Swing. It is making calls to Swing and we will call it Swing, but we get to interact with it in a way that is unique to Scala. This makes things simpler and is a big part of the reason that GUIs are included this early in the text.

The way that the various GUI libraries are built on top of one another makes it so that we will be using a little bit from each one. The Scala Swing library is where we will focus most of the time. The types we use for it are in the scala.swing and scala.swing.event packages. Every so often we might have to go back down to the Java Swing libraries which are found in javax.swing and various packages under it. There will even be a need to go down to AWT occasionally. We will be working with a fair number of AWT types in the next chapter. Those will come from the java.awt package and its subpackages.

# 11.2 GUI Components

The construction of GUIs is very modular. They are constructed by putting together different pieces called Components. The specific types that we use, such as Button, are subtypes of the more general Component type. Subtyping was discussed briefly in section 7.5.3 and will be discussed in more detail in chapter 19.

# 11.2.1 Frames and Windows

To display a GUI we need to start by bringing up a window. There is more than one type of window. The type that we will use as a main window for an application is called

1 You might wonder about the javax package name. There are several libraries in Java that begin this way. These are libraries that started off as extension packages that were not part of the standard libraries. When they were brought into the standard libraries the original name was kept so as not to break existing code that used them.