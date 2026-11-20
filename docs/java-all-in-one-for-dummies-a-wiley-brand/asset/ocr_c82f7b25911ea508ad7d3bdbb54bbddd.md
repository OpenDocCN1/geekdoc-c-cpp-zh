# Chapter 5: Working with Dates and Times

# In This Chapter

+   - Understanding human and computer dates and times
+   - Using java.time classes to represent dates and times
+   - Comparing dates and times
+   - Performing calculations with dates and times
+   - Formatting dates and times

> Does anybody really know what time it is? Does anybody really care about time?

So mused Robert Lamm of The Chicago Transit Authority (later known as simply Chicago) in 1969.

I'm not sure who cared much about time in 1969, but I do know that the people who designed the original version of Java in 1995 didn't care much about it, at least as evidenced by the weak classes they provided for working with times and dates in the java.util package. Java programmers have long struggled with simple calculations involving dates and times, such as determining what the date will be 45 days from today or calculating the number of days between two given dates.

![](bbox=[0.13, 0.66, 0.18, 0.72])

Java 8 changes all that. Java 8 provides an entirely new framework for working with dates and times, usually referred to as the Date-Time API. This new API is pretty complicated, involving about 50 new classes and interfaces and hundreds of new methods. In this chapter, I'll introduce you to just a few of the most important and useful classes of the new Date-Time API. Then you can explore the rest online via Oracle's documentation at http://download.java.net/jdk8/docs/api/index.html.

# Pondering How Time is Represented

Before I launch into the details of the new Date-Time API's classes, let's review a few basic concepts about time. Probably the most important basic concept to understand about time (at least from a programming point of view) is that computers and humans use two entirely different methods of