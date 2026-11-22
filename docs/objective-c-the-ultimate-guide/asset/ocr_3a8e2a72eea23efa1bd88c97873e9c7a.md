# An Illustration of Facade Design Pattern

The computer startup is the best illustration of a Facade design pattern. Many components, such as RAM, hard disc, and motherboard, are required for the computer to boot. A computer will present all capabilities via a single interface to simplify the process.

The Facade design pattern accomplishes the same goal by concealing the system's complexity and facilitating the client's access to the system.

# DECORATOR

The Decorator design dynamically adds behaviors and responsibilities to an object without altering its code. It is an alternative to subclassing in which the functionality of a class is altered by wrapping it in another object.

Category and Delegation are two typical implementations of this pattern in Objective-C. Extensions and Delegate are two extremely typical implementations of this paradigm in Swift.

This is used to separate implementation-specific behavior from the generic class. Many iOS UI components, such as UIScrollView, employ delegates to control their behavior. As this is an application-specific job, the UIScrollView class is unaware of the scrolled content. To inform the application of scrolling events, the UIScrollViewDelegate is used. The application may implement the delegate and intercept the scrolling events given by UIScrollView.

# When Should We Use a Decorator Pattern?

When an expansion is required, the Decorator design pattern is used. For instance, the Windows operating system features need “optional” components such as the title bar, status bar, and scrollbars.

Objects also implement the “decoration” extension of this design style. These objects have a similar interface, characteristics, superclass, and intermediate superclasses.

# Example of Decorator Style Design

The Decorator dynamically assigns additional object responsibilities. The decorations put on pine or fir trees are known as decorators. Decorate a tree with lights, garland, candy canes, glass ornaments, etc.

The decorations have little influence on the overall aesthetic of the tree, which remains recognized as a Christmas tree regardless of its presence. The installation of lights, which can “light up” a Christmas tree, may display additional functionality.