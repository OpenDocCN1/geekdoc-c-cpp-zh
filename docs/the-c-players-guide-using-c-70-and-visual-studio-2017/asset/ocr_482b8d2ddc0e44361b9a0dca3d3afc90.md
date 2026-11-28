to switch to, but it does a pretty good job, so that's one less thing we need to worry about. This switching is called a context switch.

All threads will be treated fairly equally, but they will get switched around from time to time. It's something that you need to be aware of, and even write your code in a way that can handle it. If you fail to do it correctly, you can end up with strange intermittent errors that only appear to happen on Tuesdays where you eat tacos for lunch and the moon is waning. We'll talk more about dealing with this in the section about Thread Safety.

There's a lot that goes into threading, and we simply don't have enough time to discuss all of the ins and outs of it here. So we won't. Instead, we'll take a look at the basics of threading, and I'll allow you to dig further into threading as you need it.

# ## Threading Code Basics

We'll start out with a very simple example of how to start a new thread. To get started, let's say we have some work we want to do on a separate thread. This can really be anything, but let's say it is this:

```
```csharp
public static void CountTo100()
{
    for (int index = 0; index < 100; index++)
        Console.WriteLine(index + 1);
}
```
```

To run this in a separate thread, you will need to create a new thread, tell it what method to run, and then start it. The following code does this:

```
```csharp
Thread thread = new Thread(CountTo100);
thread.Start();
```
```

You'll also need to add a new using directive to get access to the Thread class (using System.Threading;) like we discussed back in Chapter 27.

The first line creates a new Thread object, but take a look at that constructor. We've passed in the method that we want to run as a parameter. This is using a delegate. (Another good use of delegates!) This happens to be the ThreadStart delegate, which has a void return type and no parameters, so the method we use needs to match that.

After we call the Start method, a new thread will be created and will start executing the method we told it to run (CountTo100). At that point, we have two threads: the original thread, and the new one that running in CountTo100.

To have the original thread wait at some point for this new thread to terminate, we use the Join method:

```
```csharp
thread.Join();
```
```

When a thread runs into this statement, it freezes and waits there until the other thread finishes up, effectively joining the execution of the two threads.

You can create as many threads as you want. As I mentioned earlier, they'll all get their fair share of the total processor time. (Though you don't want to have too many threads, because it takes time to create them all, and more threads means more frequent context switches, which take time.)

For example, here is some code that runs two threads and waits for them to finish:

```
```csharp
using System;
using System.Threading;
```
```