# # Threads

+   - Threading allows you to run sections of code simultaneously.
+   - Starting a new thread: `Thread thread = new Thread(MethodNameHere); thread.Start();`
+   - In the above code, the method must have a void return type with no parameters.
+   - Alternatively, `ParameterizedThreadStart` lets you pass in a parameter (object) to the method.
+   - You can wait for a thread to finish with the `Join` method: `thread.Join();`
+   - If you need to worry about thread safety (preventing problems when multiple threads are modifying the same data), you can use the `lock` keyword: `lock(APrivateObject) { /* code in here is thread safe */ }`

Back in the day, all computers had one processor. Nowadays, they usually have a lot more than one. (More specifically, this is usually done by having multiple cores that are all a part of the same processor chip.) I’m currently working on a computer with four processors, each of which is “hyper-threaded,” making it appear that I have a total of eight processors. And this computer isn’t even all that fancy. There are machines out there that have 16 or 32 processors, or even hundreds or thousands, all working together. (Turns out, they’re kind of expensive.) You could even set up a program to hand off work to other computers across the network, giving you an unlimited number of processors at your disposal.

Computers have a lot of power, but unless you intentionally structure your code to run on multiple processors, it will only ever use one. Think of all of that raw computing power going to waste!

In this chapter, we’re going to take a look at threading. The basic process of threading is that we can take chunks of code that are independent of each other and make them run in separate threads. A thread is almost like its own program, in that the computer will run multiple threads all at the same time on different processors. (For the record, a thread is not its own program. It still shares memory with the program/process that created it.)

When many threads are running, each processor will run a thread for a while, and then suddenly switch it out for a different one. The computer gets to decide when it is time to make the switch and which thread