# Chapter 6

# WinRT and MVVM

In structuring software, one of the main guiding rules is the separation of concerns. A large application is best developed, debugged, and maintained by being separated into specialized layers. In highly interactive graphical environments, one obvious separation is between presentation and content. The presentation layer is the part of the program that displays controls and other graphics and interacts with the user. Underlying this presentation layer is business logic and data providers.

To help programmers conceptualize and implement separations of concerns, architectural patterns are developed. In XAML-based programming environments, one pattern that has become extremely popular is Model-View-ViewModel, or MVVM. MVVM is particularly suited for implementing a presentation layer in XAML and linking to the underlying business logic through data bindings and commands.

Unfortunately, books such as this one tend to contain very small programs to illustrate particular features and concepts. Very small programs often become much larger when they are made to fit an architectural pattern! MVVM is overkill for a small application and may very well obfuscate rather than clarify.

Nevertheless, data binding and commanding are an important part of the Windows Runtime, and you should see how they help implement an MVVM architecture.

# MVVM (Brief and Simplified)

As the name suggests, an application using the Model-View-ViewModel pattern is split into three layers:

+   - The Model is the layer that deals with data and raw content. It is often involved with obtaining and maintaining data from files or web services.
+   - The View is the presentation layer of controls and graphics, generally implemented in XAML.
+   - The View Model sits between the Model and View. In the general case, it is responsible for making the data or content from the Model more conducive to the View.

It's not uncommon for the Model layer to be unnecessary and therefore absent, and that's the case for the programs shown in this chapter.

If all the interaction between these three layers occurs through procedural method calls, a calling hierarchy would be imposed: