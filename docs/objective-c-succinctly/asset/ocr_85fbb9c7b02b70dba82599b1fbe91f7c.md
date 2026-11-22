# Chapter 1 Hello, Objective-C

This chapter is designed to help you acclimate to Objective-C programming style. By the end of this chapter, you will be able to instantiate objects, create and call methods, and declare properties. Remember that the goal is to provide a very brief survey of the major object-oriented aspects of Objective-C, not a detailed description of each component. Later chapters fill in many of the conceptual details omitted from this chapter.

# Creating a Class

Included code sample: HelloObjectiveC With Class

Let’s dive right in and create a new Objective-C file. In the Xcode IDE, navigate to File > New > File... or use the Cmd4-N shortcut to add a file to your project. The next dialog lets you select which kind of file you would like to create. Under the Cocoa Touch category, select Objective-C class.

![](bbox=[0.43, 0.42, 0.56, 0.49])

Figure 10: The Objective-C class icon

You’re given an opportunity to specify a name for your new class. Let’s call our class Person. For the parent class, use NSObject, which is the top-level object from which all Objective-C classes inherit.

![](bbox=[0.26, 0.6, 0.73, 0.68])

Figure 11: Defining a new Person class

Clicking Next will open a file browser and ask you to enter a Group for your class, as well as a Target. Use the default Group, which should be HelloObjectiveC. Groups are an Xcode-specific mechanism for grouping similar files, but they aren’t implemented on the file level. Our new class will appear in the same folder as the rest of the project files, regardless of what group it’s in. For Targets, make sure HelloObjectiveC is selected. This ensures the new class is compiled whenever we build the HelloObjectiveC target.