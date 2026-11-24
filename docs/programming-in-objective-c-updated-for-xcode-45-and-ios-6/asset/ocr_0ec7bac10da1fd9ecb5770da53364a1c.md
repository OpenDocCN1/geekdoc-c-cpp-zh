# 134 Chapter 7 More on Classes

Note that this file does not include the definition of the Fraction class. However, it does import a file called Fraction.h.

Typically, a class declaration (that is, the @interface section) is placed in its own file, called class.h. The definition (that is, the @implementation section) is normally placed in a file of the same name, using the extension .m instead. So let's put the declaration of the Fraction class in the file Fraction.h and the definition in Fraction.m.

To do this in Xcode, select New File from the File menu. In the left pane, select Cocoa. In the top-right pane, select Objective-C class. Your window should appear as shown in Figure 7.1.

Click Next. Type in Fraction.m for the file name. Leave the box that reads Also Create Fraction.h checked. The location for this file should be the same folder that contains the FractionTest.m file. Your window should look like Figure 7.2.

![](bbox=[0.31, 0.37, 0.68, 0.6])

Figure 7.1 Xcode New File menu.

Now click Finish. Xcode has added two files to your project: Fraction.h and Fraction.m. Figure 7.3 shows this.

We're not working with Cocoa here, so change the line in the file Fraction.h that reads

```
#import <Cocoa/Cocoa.h>
```

to read

```
#import <Foundation/Foundation.h>
```