```
timeUp = true
}
}
}
countThread.start()
println("Enter your age. ")
while(!timeUp && !Console.in.ready()) {
Thread.sleep(10)
}
if(timeUp) {
val age = readInt()
answered = true
if(age<18) println("Sorry, you can't come here.")
else println("Welcome.")
}
```

This code introduces another mutable Boolean variable that keeps track of whether time has expired. At the end of the countdown this variable is set to be true.

The more interesting part occurs right after the prompt for the users age. Here you find a while loop like this.

```
while(!timeUp && !Console.in.ready()) {
Thread.sleep(10)
}
```

This loop will stop under one of two conditions, either time must run out, or Console.in must be ready. To understand this second condition requires some digging through the Application Programming Interface. The object scala.Console is what you read from when you do calls like readInt or what you write to when you do println. The input comes through an object called Console.in which is a java.io.BufferedReader. We will talk more about the various classes in java.io in the next chapter, but for now we can know that this type has a method called ready that will tell you when you can read from it without having this block.

Inside the loop is another call to Thread.sleep(). This is here simply to prevent the while loop from doing a “busy wait” and making the processor do a lot of extra work for no real reason. It will still check if the user has input something or if time has run out 100 times each second. This is more than sufficient for the type of user interaction that we have here. After the loop the same code from before appears inside an if so that it will not happen if the loop stopped as a result of time running out.

# 21.2.1 Problems with Threads

This example shows how simple using threads can be. Unfortunately, a lot of that apparent simplicity masks the many problems that can occur when you are using threads. The challenges of multithreading are the reason it is not done unless it is really needed. The two main problems that one runs into are called RACE CONDITIONS and DEADLOCK. We’ll look at each of these in turn.

# 21.2.1.1 Race Conditions

The term race condition is used to describe a situation where the outcome of a program can depend on the order in which threads get to a different point in a program. Typically, if you run a program with the same inputs, you expect to have the same outputs. This