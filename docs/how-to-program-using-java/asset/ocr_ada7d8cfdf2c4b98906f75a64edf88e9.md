change the plan and Elvis would have to go through all the upheaval of changing his program again. Elvis is going to have to think of a better method.

There is indeed a better way to write this method. The approach is to write a simple program that allows each of the methods to be called on an object. This can then be used to carry out whatever test plan is required. The program does not have to produce a dialogue that is especially neat since it will only be used by a tester (who may well also be the programmer). It might show a menu like this:

+   1. Add a Job
+   2. Delete a Job
+   3. List Current Jobs
+   4. Count Current Jobs
+   5. Jobs Current Jobs
+   0. Exit

with each menu option corresponding to one method.

Programs like this take more time to write than the simple approach from the last example, but all such programs for any class follow the same basic pattern. In this case the program must first create an object in the same way as the last attempt. This is manipulated in a menu controlled by a loop and a boolean:

```
Reminders elvisJobs = new Reminders ();
boolean finished = false;
do {
    System.out.println ("1. Add a Job");
    System.out.println ("2. Delete a Job");
    System.out.println ("3. List Current Jobs");
    System.out.println ("4. Count Current Jobs");
    System.out.println ("5. Jobs to do");
    System.out.println ("0. Exit");
    System.out.println ();
    System.out.print ("Choice : ");
    choice = Console.readInt ();
} while (!finished);
```

The choice entered by the user' is then processed in a simple switch statement. An if statement could be used, of course, but the switch is rather neater in this case. Each part of the switch is straightforward even if the statement itself is quite long.

```
switch (choice) (
    case 1: System.out.print ("Enter new job : ");
            elvisJobs.addJob (Console.readString ());
            System.out.println ("Added.");
            break;
    case 2: System.out.print ("Enter job to delete : ");
            if (elvisJobs.removeJob (Console.readString ())) (
```

4 It would, of course, be an extremely good idea to check this version of the method before carrying on to worry about what the user had entered. There is very little point in trying to process some input from the user without first checking that it's as expected!