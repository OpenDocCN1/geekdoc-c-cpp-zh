# Chapter 17

# Bigger Programs/New Tools

+   17.1 Eclipse IDE .................................................... 423
+   17.2 Concurrent Versions System (CVS) ............................ 430
+   17.2.1 Making the Repository ...................................... 430
+   17.2.2 Set-up in Eclipse ............................................ 430
+   17.2.3 Getting Access on Other Systems ........................... 432
+   17.2.4 Repository Usage and Rules ................................ 432
+   17.3 Scaladoc Comments .............................................. 433
+   17.4 End of Chapter Material ........................................ 434
+   17.4.1 Summary of Concepts ........................................ 434
+   17.4.2 Exercises ...................................................... 435
+   17.4.3 Projects ....................................................... 435

We have been working in the command-line environment this far because it is a good thing to know it and it works very well for both the REPL and scripts. It supported the little steps that we needed to take early on. However, it is now time to move beyond scripts and write larger programs as applications. This can be done using the command-line, as was described in the last chapter, but there are easier ways.

# 17.1 Eclipse IDE

Large scale software is generally developed with the assistance of many tools, including an Integrated Development Environment (IDE). At this point we want to move our own efforts from the command-line to an IDE. For this book we have chosen to work with the Eclipse IDE. There are others that you can certainly try, but Eclipse supports many languages and is one of the first platforms for which a Scala plug-in was created. It is also the IDE that is being officially supported for Scala by Typesafe.

The IDE makes it a lot easier to manage the multiple files that are typically created when writing larger applications. It also automates the process of compiling the code and can show you syntax errors as you are writing the code.

You can download Eclipse for free from http://www.eclipse.org. There are multiple different versions of Eclipse that have been customized for different types of usage. You should download the Classic version. Follow their instructions for installation. When you run Eclipse it will ask you for a workspace directory. The default should be perfectly fine to start with. The first time you run Eclipse you will get a welcome screen that looks something like figure 17.1. You can spend as much time as you like running through the tutorials and other information they have. When you are ready to start programming, click the bubble that takes you to the workspace.

Figure 17.2 shows what the Eclipse workspace will look like when you first run it. The