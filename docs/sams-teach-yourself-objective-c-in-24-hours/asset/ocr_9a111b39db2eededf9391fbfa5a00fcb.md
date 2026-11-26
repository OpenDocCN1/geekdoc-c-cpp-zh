+   10. Make certain you add an import for the header file of the category to the top of AppDelegate.m.

```
#import "UIApplication+SampleCategory.h"
```

+   11. Place a breakpoint at the beginning of the method you built in the category in step 7.

+   12. Build and run the app. You should see the results shown in Figure 18.3. The app stops at the breakpoint in the category.

![](bbox=[0.03, 0.28, 0.84, 0.62])

FIGURE 18.3 The method in the category is executed.

# Using Class Extensions

Class extensions are also known as anonymous categories. They can be used to redefine properties, variables, and methods that you do not want to expose in the class’s interface file. Over the past several years, they have gained in popularity, and they are created by default in many of the Xcode templates. These class extensions are often empty, but they are ready for you to use them to define properties and methods that aren’t visible in the public interface.

You can redeclare properties in an anonymous category (changing readonly to readwrite for example) or declare methods that you want to totally hide from people who have access to the interface file of the class.