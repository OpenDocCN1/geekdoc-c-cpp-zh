# 23.11 Multithreading in JavaFX

JavaFX applications present a unique set of challenges for multithreaded programming. All JavaFX applications have a single thread, called the JavaFX application thread, to handle interactions with the application’s controls. Typical interactions include rendering controls or processing user actions such as mouse clicks. All tasks that require interaction with an application’s GUI are placed in an event queue and are executed sequentially by the JavaFX application thread.

JavaFX’s scene graph is not thread safe—its nodes cannot be manipulated by multiple threads without the risk of incorrect results that might corrupt the scene graph. Unlike the other examples presented in this chapter, thread safety in JavaFX applications is achieved not by synchronizing thread actions, but by ensuring that programs manipulate the scene graph from only the JavaFX application thread. This technique is called thread confinement. Allowing just one thread to access non-thread-safe objects eliminates the possibility of corruption due to multiple threads accessing these objects concurrently.

It’s acceptable to perform brief tasks on the JavaFX application thread in sequence with GUI component manipulations—like calculating tips and totals in Chapter 12’s Tip Calculator app. If an application must perform a lengthy task in response to a user interaction, the JavaFX application thread cannot render controls or respond to events while the thread is tied up in that task. This causes the GUI to become unresponsive. It’s preferable to handle long-running tasks in separate threads, freeing the JavaFX application thread to continue managing other GUI interactions. Of course, you must update the GUI with the computation’s results from the JavaFX application thread, rather than from the worker thread that performed the computation.3

# Platform Method runLater

JavaFX provides multiple mechanisms for updating the GUI from other threads. One is to call the static method runLater of class Platform (package javafx.application). This method receives a Runnable and schedules it on the JavaFX application thread for execution at some point in the future. Such Runnables should perform only small updates, so the GUI remains responsive.

# Class Task and Interface Worker

Long-running or compute-intensive tasks should be performed on separate worker threads, not the JavaFX application thread. Package javafx.concurrent provides interface Worker and classes Task and ScheduledService for this purpose:

+   - A Worker is a task that should execute using one or more separate threads.
+   - Class Task is a Worker implementation that enables you to perform a task (such as a long-running computation) in a worker thread and update the GUI from the JavaFX application thread based on the task’s results. Task implements several interfaces, including Runnable, so a Task object can be scheduled to execute in a

3. Like JavaFX, Swing uses a single thread for handling interactions and displaying the GUI. Swing’s similar capabilities to the JavaFX concurrency features discussed in this section are located in package javax.swing. Class SwingUtilities’ method invokeLater schedules a Runnable for later execution in the so-called event-dispatch thread. Class SwingWorker performs a long-running task in a worker thread and can display results in the GUI from the event-dispatch thread.