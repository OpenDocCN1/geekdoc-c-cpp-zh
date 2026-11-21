```
C:\CB\Chapter.09>MilesPerGallon
Enter miles driven: 100
Enter gallons of gas purchased: 5
You got 20 miles per gallon
C:\CB\Chapter.09>MilesPerGallon
Enter miles driven: 100
Enter gallons of gas purchased: 0
Unhandled Exception: System.DivideByZeroException: Attempted to divide by zero.
   at MilesPerGallon.Main()
C:\CB\Chapter.09>_
```

Figure 9-2 Two executions of MilesPerGallon program

> NOTE When the user enters a 0 for gallons in the MilesPerGallon program, a dialog box reports that the application has stopped working and needs to close. Because this error is intentional for demonstration purposes, you can ignore the message by clicking Close program.

In the first execution of the MilesPerGallon program in Figure 9-1, the user entered two usable integers, and division was carried out successfully. However, in the second execution, the user entered 0 for gallons of gas, and the error message indicates that an unhandled exception named System.DivideByZeroException was created. The message gives further information ("Attempted to divide by zero."), and shows the method where the exception occurred—in "MilesPerGallon.Main()."

> NOTE The DivideByZeroException object was generated automatically by C# as it is an instance of the DivideByZeroException class that has four ancestors. It is a child of the ArithmeticException class, which descends from the SystemException class. The SystemException class derives from the Exception class, which is a child of the Object class.

Just because an exception occurs and an Exception object is created, you don't necessarily have to deal with it. In the MilesPerGallon class, you simply let the offending program terminate; that's why the error message in Figure 9-2 indicates that the Exception is "Unhandled." However, the termination of the program is abrupt and unfriendly. When a program divides two numbers, or even performs a more trivial task like playing a game, the user might be annoyed if the program ends abruptly. If the program is used for air-traffic control or to monitor a patient's vital statistics during surgery, an abrupt conclusion could be disastrous. Object-oriented error-handling techniques provide more elegant solutions than simply shutting down.

> NOTE Programs that can handle exceptions appropriately are said to be more fault tolerant and robust than those that do not. Fault-tolerant applications are designed so that they continue to operate, possibly at a reduced level, when some part of the system fails. Robustness represents the degree to which a system is resilient to stress, maintaining correct functioning.