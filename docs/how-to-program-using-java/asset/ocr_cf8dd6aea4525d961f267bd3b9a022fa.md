This is correct but is needlessly long. In general, any attempt to use the == operator with Boolean values can be written in a much shorter form. This is also a handy way to avoid possible errors; remember the warning about using = in this situation to avoid.

There is now one method to go: Elvis wants to be able to print out a list of all his jobs. There is currently no way to output anything at all, so we'll implement this by first adding a toString method to print out the details of a single job. Since we know that all the jobs are String objects, this is quite easy:

```
```java
public String toString ()
{
    String rem = "Current Jobs:\n";
    for (int i = 0; i < jobs.size(); i ++) {
        rem += "Job #" + (i + 1) + ": "
        + jobs.get (i) + ".\n";
    }
    return rem;
}
```
```

The method to print all the details then just needs to print this string returned from this method:

```
```java
public void listJobs ()
{
    System.out.print (toString ());
}
```
```

Finally, a better version of this method would deal with the possibility that Elvis might be at total leisure with no jobs to do. The jobsToDo method can detect that, and a suitable message can be displayed instead of the list of jobs:

```
```java
public void listJobs ()
{
    if (jobsToDo ()) {
        System.out.print (toString ());
    }
    else {
        System.out.println ("There are no current jobs.");
    }
}
```
```

The class is complete!

# Example 2 – Testing jobs

Elvis is keen to launch straight into writing his program using his new class. Buddy is somewhat alarmed at this plan, and points out that Elvis should really test his class properly first. After all, he could end up with a program that doesn't work properly because of some error in the class.

Buddy is, of course, quite right. Elvis needs to write a program so that he can test the class. This program (such programs are usually called "driver" programs) doesn't need to do anything especially complicated; it just needs to allow Elvis to use all the methods of his class so that he can test them.

This is a case where the main method of the class can come in useful. Elvis's class is intended for use by other programs; it doesn't "do" anything itself. The plan is to write a quick program in the main method to help with the testing.