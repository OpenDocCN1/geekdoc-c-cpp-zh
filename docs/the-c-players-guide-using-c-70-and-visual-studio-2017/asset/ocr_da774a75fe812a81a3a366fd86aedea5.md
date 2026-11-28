Try It Out!

Frog Racing. Let's make a little simulator for a frog race. The idea is that there are multiple frogs that are lined up and competing against each other to jump across a finish line. In order to finish the race, a frog needs to jump a total of 10 times. Each frog runs on its own thread, and we’ll have three total.

To do this, create a method that matches the ParameterizedThreadStart delegate. As input, the object that is passed in will be the frog’s number. Inside that method, use a loop to print out “Frog #X jumped” and then use Thread.Sleep and a Random object to have the frog/thread sleep for a random amount of time between 0 and 1 seconds. When the frog/thread has jumped ten times and the loop ends, print out “Frog #X finished.” (Generating random numbers is discussed in Chapter 16.)

Start the frog race by creating three separate threads and starting them all with different numbers. Wait for each thread to finish using the Join method.

# Thread Safety

We've covered the basics of threading, but it is worth looking at another, more advanced threading topic. Not all situations need to be worried about this, but some do, so it is worth knowing a little about.

In the examples that we've done so far, each thread has been working with its own data. But what if there was something that they had to share? Remember that threads get swapped out whenever the operating system decides, and a thread may actually be in the middle of something important when that context switch hits.

To help explain the concept of thread safety, I'm going to draw on a real-world example. Imagine you're driving your car down a road that has three lanes. You're on the outside lane (the black car), and another car is on the inside lane (the white car):

![](bbox=[0.38, 0.54, 0.66, 0.65])

You want to change lanes to the middle. The normal process is that you look over into that other lane, make sure it is clear, and if so, you move over. But what if the white car was doing the same thing, without knowing it? The other driver looked as well, saw that the white lane was clear, and moved over. Unless one of you realizes the problem, you're headed for a crash.

Like with the cars, when you have multiple threads that are using any of the same resources, if you aren't careful, two threads can run into each other and cause problems.

Imagine even the simple problem of adding one to a variable. To do this, the computer will do the following steps:

+   - Read the current value from the variable.
+   - Do the math to figure out the result of adding 1 to the value.
+   - Store the new value back in the variable.

Now, imagine that two separate threads are both given the task of adding 1 to the variable. In a normal “happy” scenario, this variable should get incremented twice.