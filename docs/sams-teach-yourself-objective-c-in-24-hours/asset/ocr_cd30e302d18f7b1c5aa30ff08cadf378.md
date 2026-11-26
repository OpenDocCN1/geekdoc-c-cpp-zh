# TIP

Using a prefix is not required, but it can prevent you from winding up with a collection of unrelated classes with the same or similar names.

Because prefixes are used to help you organize your code, make certain that you do not use Apple’s own prefixes such as UI (in Cocoa Touch) and NS (in both Cocoa and Cocoa Touch). Many Apple prefixes are two letters long, so you might want to use three letters for your own prefixes. Also remember that prefixes help you organize your code, but they do not enforce rules: You are free to ignore them and destroy your carefully thought-out organizational scheme.

A class name starts with a capital letter; if it consists of several words, they are separated by internal capital letters rather than underscores or other delimiters. (This technique is often called CamelCase.) Thus, a currency converter class might be called `CurrencyConverter`. If you are writing it as part of a project called Basic Objective-C Programming, you might prefix it to create `BOCurrencyConverter`.

# TIP

Because the classes in this book typically are designed for reuse, in most cases they do not have prefixes.

# TRY IT YOURSELF

# Create a Class with Xcode

You certainly can start by using a text editor to write your class code, but, with Xcode, it is much easier to let Xcode do the work. Except in very unusual circumstances, you do not write a class on its own; you write it in the context of a project. For illustrative purposes, the Testbed iOS project from Hour 6 is used here. You use a series of steps such as the following:

+   1. If you are using a testbed as described in Hour 6, open it and create a new branch. You might call it Classes.
+   
+      Alternatively, create a new app from a template. It really doesn’t matter what the project is for the purpose of this hour.
+   
+   2. Show the project navigator at the left of the workspace window, as shown in Figure 7.1.
+   
+   3. Select a group in the navigator. You can easily rearrange files and groups later so this is not a life-or-death choice. The overall project group—Testbed iOS, in this case—is a good starting point.

# NOTE

Remember: Groups look like file folders, but are not folders or directories on disk.