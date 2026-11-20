![](bbox=[0.135, 0.115, 0.205, 0.195])

The listings in this chapter, as well as throughout the book, are available at www.dummies.com/extras/javaaio.

# ## Understanding Threads

A thread is a single sequence of executable code within a larger program.
All the programs shown so far in this book have used just one thread — the
main thread that starts automatically when you run the program — but Java
lets you create programs that start additional threads to perform specific
tasks.

You're probably familiar with programs that use threads to perform several
tasks at the same time. Here are some common examples:

+   - Web browsers can download files while letting you view web pages. When
+   you download a file in a web browser, the browser starts a separate thread
+   to handle the download.
+   
+   - E-mail programs don't make you wait for all your messages to download
+   before you can read the first message. Instead, these programs use
+   separate threads to display and download messages.
+   
+   - Word processors can print long documents in the background while you
+   continue to work. These programs start a separate thread to handle print
+   jobs.
+   
+   - Word processors can also check your spelling as you type. Depending
+   on how the word processor is written, it may run the spell check in a
+   separate thread.
+   
+   - Game programs commonly use several threads to handle different parts
+   of the game to improve the overall responsiveness of the game.
+   
+   - All GUI-based programs use at least two threads — one thread to run
+   the application’s main logic and another thread to monitor mouse and
+   keyboard events. You find out about creating GUI programs in Java in
+   Book VI.
+   
+   - Indeed, the Java Virtual Machine itself uses threading for some of its
+   housekeeping chores. The garbage collector, for example, runs as a
+   separate thread so it can constantly monitor the state of the VM’s
+   memory and decide when it needs to create some free memory by
+   removing objects that are no longer being used.

![](bbox=[0.155, 0.665, 0.225, 0.735])