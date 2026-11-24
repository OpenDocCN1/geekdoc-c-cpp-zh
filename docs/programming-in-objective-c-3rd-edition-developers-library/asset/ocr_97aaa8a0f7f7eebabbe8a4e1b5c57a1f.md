Note that this file does not include the definition of the Fraction class. However, it does import a file called Fraction.h.

Typically, a class declaration (that is, the @interface section) is placed in its own file, called class.h. The definition (that is, the @implementation section that contains the code) is normally placed in a file of the same name, using the extension .m instead. So let's put the declaration of the Fraction class in the file Fraction.h and the definition in Fraction.m.

To do this in Xcode, select New File from the File menu. In the left pane, select Cocoa Touch. In the top-right pane, select Objective-C class. Your window should appear as shown in Figure 7.1.

![](bbox=[0.22, 0.32, 0.78, 0.58])

Figure 7.1 Xcode New File menu.

Click Next. Make sure Subclass of NSObject is selected. Click Next again. Type in Fraction.m for the Save As: file name You can leave the default values for the other fields. Your window should look like Figure 7.2.

![](bbox=[0.3, 0.7, 0.7, 0.88])

Figure 7.2 Adding a new class to your project.