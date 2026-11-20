**Performance Tip 1.1** Using Java API classes and methods instead of writing your own versions can improve program performance, because they're carefully written to perform efficiently. This also shortens program development time.

# 1.9 A Typical Java Development Environment

We now explain the steps to create and execute a Java application. Normally there are five phases—edit, compile, load, verify and execute. We discuss them in the context of the Java SE 8 Development Kit (JDK). See the Before You Begin section for information on downloading and installing the JDK on Windows, Linux and macOS.

# Phase 1: Creating a Program

Phase 1 consists of editing a file with an editor program, normally known simply as an editor (Fig. 1.6). Using the editor, you type a Java program (typically referred to as source code), make any necessary corrections and save it on a secondary storage device, such as your hard drive. Java source code files are given a name ending with the .java extension, indicating that the file contains Java source code.

![](bbox=[0.146, 0.432, 0.853, 0.517])

Fig. 1.6 | Typical Java development environment—editing phase.

Two editors widely used on Linux systems are vi and emacs (). Windows provides Notepad. macOS provides TextEdit. Many freeware and shareware editors are also available online, including Notepad++ (http://notepad-plus-plus.org/), EditPlus (http://www.editplus.com), TextPad (http://www.textpad.com), jEdit (http://www.jedit.org) and more.

Integrated development environments (IDEs) provide tools that support the software development process, such as editors, debuggers for locating logic errors that cause programs to execute incorrectly and more. The most popular Java IDEs are:

+   - Eclipse (http://www.eclipse.org)
+   - IntelliJ IDEA (http://www.jetbrains.com)
+   - NetBeans (http://www.netbeans.org)

On the book's website at http://www.deitel.com/books/jhtp11

we provide videos that show you how to execute this book's Java applications and how to develop new Java applications with Eclipse, NetBeans and IntelliJ IDEA.

# Phase 2: Compiling a Java Program into Bytecodes

In Phase 2, you use the command javac (the Java compiler) to compile a program (Fig. 1.7). For example, to compile a program called Welcome.java, you'd type