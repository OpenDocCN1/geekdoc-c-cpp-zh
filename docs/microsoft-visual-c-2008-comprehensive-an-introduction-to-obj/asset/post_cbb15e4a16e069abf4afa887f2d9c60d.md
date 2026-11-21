
Deadlock occurs when two Threads must wait for each other to do something before either can progress.

Thread synchronization is the process of excluding all but one thread from an object to avoid timing errors when accessing data.

A race hazard is a flaw in a system in which the results of a process are critically dependent on the timing of other processes.

The Monitor class provides the means to lock objects to implement synchronized access to shared data.

Locking an object means that only one thread can access it.

The ready queue contains the threads that are ready to obtain a lock.

The waiting queue contains the threads that are waiting for notification of a change in the state of the locked object.

Syntactic sugar refers to any programming construct that makes programs easier to read and write.

## REVIEW QUESTIONS

1. A thread is the ______ one set of program statements.
   - a. amount of memory occupied by
   - b. flow of execution of
   - c. machine language code for
   - d. area of memory occupied by

2. A modern computer with a single CPU can execute ______ statement(s) at a time.
   - a. one
   - b. two
   - c. at least several dozen
   - d. at least several thousand

3. If you use a computer with a single processor, you can execute ______ concurrently.
   - a. only one thread
   - b. several threads
   - c. any number of threads
   - d. You cannot execute multiple threads on a single-processor computer.

4. You achieve ______ by starting more than one Thread object.
   - a. polythreading
   - b. bithreading
   - c. multithreading
   - d. buffered threading

5. With timeslicing, each thread receives a small segment of processor time, called a _______.
   - a. millisecond
   - b. quark
   - c. slice
   - d. quantum

6. Which of the following states is not possible for a Thread?
   - a. Altered
   - b. WaitSleepJoin
   - c. Suspended
   - d. Unstarted

7. A thread can be in _______ at a given point in time.
   - a. one state
   - b. two states
   - c. 10 states
   - d. any number of states

8. A ThreadStart delegate is initialized with _______.
   - a. a Thread object
   - b. a parameterless void method
   - c. an array of Thread states
   - d. nothing

9. A Running Thread might not actually be running because _______.
   - a. it might be Stopped
   - b. it might be blocked
   - c. the CPU might be busy with another Thread
   - d. it might not have been assigned a ThreadStart delegate

10. The Sleep() method accepts an argument measured in _______.
    - a. nanoseconds
    - b. milliseconds
    - c. seconds
    - d. minutes

11. You write a _______ class to surround a method so you can add usable data.
    - a. package
    - b. cover
    - c. transparent
    - d. wrapper

12. A Thread's rank in terms of preferential access to the operating system's resources is its _______.
    - a. priority
    - b. prerogative
    - c. supremacy
    - d. license

13. If you do not assign a priority to a Thread object, it assumes a priority of ______ by default.
    - a. Average
    - b. Normal
    - c. Usual
    - d. Lowest

14. Two Threads with the same priority are ______.
    - a. peers
    - b. cohorts
    - c. not allowed to be instantiated in the same method
    - d. not allowed in the same application

15. C# sometimes chooses to run a low-priority Thread to avoid ______.
    - a. construction
    - b. death
    - c. sedation
    - d. starvation

16. If the only threads remaining in a process are background threads, then ______.
    - a. one background thread gets promoted to a foreground thread
    - b. all background threads get promoted to foreground threads
    - c. each thread is terminated and the process ends
    - d. each background thread finishes in sequence

17. The process of excluding a thread from processing while another thread uses a resource is ______.
    - a. thread synchronization
    - b. boxing and unboxing
    - c. wrapping
    - d. thread management

18. Only one thread can access an object when it is ______.
    - a. running
    - b. secure
    - c. locked
    - d. local to the delegate method

19. The phrase that describes a programming language's syntactic add-ons that make programs easier to write and understand is ______.
    - a. painless programming
    - b. wrapping
    - c. locking
    - d. syntactic sugar

20. Using __________ is simply a shortcut for using both the Monitor class Enter() and Exit() methods.
    - a. monitor()
    - b. lock()
    - c. freeze()
    - d. start() and stop()

## EXERCISES

1. Create a program that holds two Threads. One Thread uses a method that displays “Loves me”, and the other displays “Loves me not”. Each method should sleep a random amount of time up to five seconds before displaying its message. Start the two Threads; the final message is the answer to your question! Save the file as LovesMe.cs.

2. a. Create a wrapper class named WriteClass that contains a field that holds a String. The class constructor accepts a friend’s name and assigns it to the String. The WriteName() method displays a single space, 1,000 times before displaying the friend’s name once. Write a program that instantiates three Threads to which you pass your first name and the first names of two friends. Start the Threads and observe which Thread wins the race—that is, finishes first. (When you run the program several times, a different Friend will win by different margins, which are represented by the spaces between the names.) Save the file as Friends.cs.

   b. Modify the Friends program so that after the three names are displayed, the program announces the winner, which was the name in the Thread that finished first. Save the file as Friends2.cs.

3. Create an application that simulates a horse race. Assign three horses to three threads that each run a method for a random amount of time, up to five seconds. Ask the user to bet on a horse, start the threads, declare the winner (the thread that finishes first), and notify the player whether the bet was correct. Save the program as HorseRace.cs.

4. Create an application that simulates making appointments at a doctor’s office. Assume there are seven appointment slots in a day, at 9, 10, and 11 a.m. and at 1, 2, 3, and 4 p.m. Also assume there are 20 patients numbered 101-120 who attempt to make an appointment during the day. Have each of 20 patient threads request one of the time slots randomly. Assign the patient to the time slot if it is available and display an appropriate message if the time slot is not available. Make sure you have placed a lock on the schedule for the duration of each patient’s request. At the end of the 20 requests, display a schedule of the day’s appointments. (Due to the nature of random numbers, some time slots during the day might not be filled.) Figure 15-24 shows a typical execution. Save the file as AppointmentSystem.cs.

![](img/eb7f478c8faf5839c481ed4df6f56c8b_737_0.png)

Figure 15-24 Typical execution of the AppointmentSystem application

5. Create an application that simulates the management of a credit card account. Assume there are two cardholders, John and Mary, who share an account. Their credit limit is $2,000. Each can make up to five transactions a week, but no transaction can be more than half the credit limit. Allow each cardholder to make random charges that are accepted if credit is available, but denied if not enough credit is left. Figure 15-25 shows a typical execution. Save the file as CreditCard.cs.

![](img/eb7f478c8faf5839c481ed4df6f56c8b_738_0.png)

Figure 15-25 Typical execution of the CreditCard application

## DEBUGGING EXERCISES

Each of the following files in the Chapter.15 folder on your Student Disk has syntax and/or logical errors. In each case, determine the problem and fix the program. After you correct the errors, save each file using the same filename preceded with Fixed. For example, save DebugFifteen1.cs as FixedDebugFifteen1.cs.

- a. DebugFifteen1.cs
- b. DebugFifteen2.cs
- c. DebugFifteen3.cs
- d. DebugFifteen4.cs

## UP FOR DISCUSSION

1. After reading this chapter, you might realize that you have experienced a lock on some data you were using. Describe such a situation and explain why the lock was a benefit to you.

2. Think of a nonprogramming analogy of a lock that is used in everyday life.
