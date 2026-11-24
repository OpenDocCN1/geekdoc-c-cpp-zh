# # Using Events in Graphical Applications

![](bbox=[0.201, 0.153, 0.869, 0.513])

# ## Key Points

Graphical applications use a large number of events. Graphical applications typically involve a lot of user interaction; when users click a button, they expect the application to respond immediately. When you develop a graphical application, you can use events to respond immediately to users when they interact with the interface. For example, a button exposes a Click event, and you can add event handlers by subscribing to the Click event; in the event handler, you add code to handle the click event and perform the appropriate logic.

# ## Threading in .NET Framework Applications

When you write a simple application, you use a single thread. All of your code runs sequentially on that thread. If a process takes a long time to complete, the application will pause while it waits for that process to finish. You will often need to develop applications that do not hang while long-running processes complete. In the .NET Framework, you solve this problem by using threads. You can use several threads in your applications. Each thread can run concurrently with other threads, which means that the application no longer needs to wait while a long-