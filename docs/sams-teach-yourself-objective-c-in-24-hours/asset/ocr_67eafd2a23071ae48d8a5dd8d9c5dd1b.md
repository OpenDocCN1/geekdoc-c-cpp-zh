By definition, these are changes needed for specific apps. If the source code for NSObject or NSApplication was readily available, users could modify it for their specific purposes and thereby fragment the platform.

# Confining Modifications to Categories

Adding the needed code in a category at runtime accomplishes the goal of modifying a class that is widely used and possibly subclassed but with an assurance that those modifications will have limited dangerous consequences. The fact that the category is compiled on its own limits potential harmful side effects. If it needs to be backed out, you do not have to make modifications in source code that was developed for other purposes. The category can be removed from the project without harm, although you have to remove any invocations of methods created in the new category.

GO TO > Hour 4, “Using Xcode 5,” p. 41, to see how to use a branch of your project to experiment with code such as a category and then back it out.

# Working with Categories

Category declarations specify the class on which they are placed. They do not specify a superclass because it is the superclass of the class on which they are placed.

Here is a typical category declaration:

```
@interface NSApplication (SampleCategory)
- (void)testCategory;
@end
```

The category name is entered in parentheses after the name of the class on which this category is placed. (The common terminology is “placing a category on a class.”)

By convention, the filenames for a category combine the class and the category name with a plus sign as in NSApplication+SampleCategory.h.

# TRY IT YOURSELF

# Create and Use a Category

You do not have to remember the naming conventions for the category files or the format of declarations. As you see in the following steps, Xcode handles this all for you:

+   1. Create a new project in Xcode. Alternatively, take an existing project and create a new branch to experiment with. In the figures of this chapter, the iOS testbed application based on the Single View Application template is used.