![](bbox=[0.126, 0.076, 0.943, 0.29])

# Figure 11-2 Two executions of MilesPerGallon program

When the user enters a 0 for gallons in the MilesPerGallon program, a dialog box reports that the application has stopped working and needs to close. Because this error is intentional for demonstration purposes, you can ignore the message by clicking Close program.

In the first execution of the MilesPerGallon program in Figure 11-2, the user entered two usable integers, and division was carried out successfully. However, in the second execution, the user entered 0 for gallons of gas, and the error message indicates that an unhandled exception named System.DivideByZeroException was created. The message gives further information (“Attempted to divide by zero.”), and shows the method where the exception occurred—in MilesPerGallon.Main().

The DivideByZeroException object was generated automatically by C#. It is an instance of the DivideByZeroException class that has four ancestors. It is a child of the ArithmeticException class, which descends from the SystemException class. The SystemException class derives from the Exception class, which is a child of the Object class.

Just because an exception occurs and an Exception object is created, you do not necessarily have to deal with it. In the MilesPerGallon class, you simply let the offending program terminate; that is why the error message in Figure 11-2 indicates that the Exception is “Unhandled.” However, the termination of the program is abrupt and unforgiving. When a program divides two numbers, or even performs a more trivial task like playing a game, the user might be annoyed if the program ends abruptly. If the program is used for air-traffic control or to monitor a patient’s vital statistics during surgery, an abrupt conclusion could be disastrous. Object-oriented error-handling techniques provide more elegant solutions than simply shutting down.

Watch the video System Exceptions.

Programs that can handle exceptions appropriately are said to be more fault tolerant and robust than those that do not. Fault-tolerant applications are designed so that they continue to operate, possibly at a reduced level, when some part of the system fails. Robustness represents the degree to which a system is resilient to stress, maintaining correct functioning.

With exception handling, a program can continue after dealing with a problem. This is especially important in mission-critical applications. The term mission critical refers to any process that is crucial to an organization.