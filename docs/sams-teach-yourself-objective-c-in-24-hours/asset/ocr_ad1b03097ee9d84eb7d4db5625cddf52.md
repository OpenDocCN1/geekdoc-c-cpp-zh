Because ARC is implementing reference counting behind the scenes, in the unlikely event that something goes wrong, understanding reference counting may help you troubleshoot the problems. However, if you are working only on new code, you can postpone learning about reference counting and just focus on ARC (as described in the following section).

# Manage Memory with Reference Counting for Created Objects

The steps that follow provide a basic overview of an object's life cycle in a reference counted environment:

+   1. Create, retain, and initialize an object (alloc does the retain behind the scenes):
+      `id myObject = [SomeObject alloc init];`
+   
+   2. Use it in your code.
+   
+   3. When you are finished with it, release it.
+      `[myObject release];`
+   
+   4. The runtime calls the object's dealloc method to release its memory after it is no longer needed. The runtime does the work after you have released the object; you don't have to do anything.

# Looking at Memory Management Before ARC

In Hour 14, “Defining a Class in an Implementation File,” you saw how to build a small converter. In Hour 14, you built it with ARC. If you were writing this code in the past (that is, before iOS 5 or Lion), you probably would have written it differently. In the listings that follow, you see comments on the lines that would have been written differently in older versions of the operating systems.

Xcode has turned on ARC starting in the Apple LLVM Compiler 3.0. The settings are in Apple LLVM 5.0 – Language – Objective-C under Build Settings for your project once you have selected your project in the project navigator—and, if necessary, scrolled down to that section. You can also manually adjust the various ARC warnings, as shown in Figure 16.1. There are additional options in Apple LLVM 5.0 – Warnings – Objective C and ARC.