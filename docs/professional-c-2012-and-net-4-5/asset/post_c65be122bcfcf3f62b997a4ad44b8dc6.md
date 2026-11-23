
}
finally
{
    // clean up
} // Point D
catch
{
    // error handling
}
finally
{
    // clean up
}
```

Although each try block is accompanied by only one catch block in this example, you could string several catch blocks together, too. This section takes a closer look at how nested try blocks work.

If an exception is thrown inside the outer try block but outside the inner try block (points A and D), the situation is no different from any of the scenarios you have seen before: Either the exception is caught by the outer catch block and the outer finally block is executed, or the finally block is executed and the .NET runtime handles the exception.

If an exception is thrown in the inner try block (point B), and a suitable inner catch block can handle the exception, then, again, you are in familiar territory: The exception is handled there, and the inner finally block is executed before execution resumes inside the outer try block (at point D).

Now suppose that an exception occurs in the inner try block but there isn’t a suitable inner catch block to handle it. This time, the inner finally block is executed as usual, but then the .NET runtime has no choice but to leave the entire inner try block to search for a suitable exception handler. The next obvious place to look is in the outer catch block. If the system finds one here, then that handler will be executed and then the outer finally block is executed. If there is no suitable handler here, the search for one continues. In this case, it means the outer finally block will be executed, and then, because there are no more catch blocks, control will be transferred to the .NET runtime. Note that the code beyond point D in the outer try block is not executed at any point.

An even more interesting thing happens when an exception is thrown at point C. If the program is at point C, it must be already processing an exception that was thrown at point B. It is quite legitimate to throw another exception from inside a catch block. In this case, the exception is treated as if it had been thrown by the outer try block, so flow of execution immediately leaves the inner catch block, and executes the inner finally block, before the system searches the outer catch block for a handler. Similarly, if an exception is thrown in the inner finally block, control is immediately transferred to the best appropriate handler, with the search starting at the outer catch block.

NOTE It is perfectly legitimate to throw exceptions from catch and finally blocks. You can either just throw the same exception again using the throw keyword without passing any exception information, or throw a new exception object. Throwing a new exception you can assign the original exception with the constructor of the new object as inner exception. This is covered in “Modifying the Type of Exception” next.

Although the situation has been shown with just two try blocks, the same principles hold no matter how many try blocks you nest inside each other. At each stage, the .NET runtime will smoothly transfer control up through the try blocks, looking for an appropriate handler. At each stage, as control leaves a catch block, any cleanup code in the corresponding finally block (if present) will be executed, but no code outside any finally block will be run until the correct catch handler has been found and run.

The nesting of try blocks can also occur between methods themselves. For example, if method A calls method B from within a try block, then method B itself has a try block within it as well.

Now that you have seen how having nested try blocks can work, let’s get into scenarios where this is very useful:

- To modify the type of exception thrown
- To enable different types of exception to be handled in different places in your code

## Modifying the Type of Exception

Modifying the type of exception can be useful when the original exception thrown does not adequately describe the problem. What typically happens is that something — possibly the .NET runtime — throws a fairly low-level exception indicating that something such as an overflow occurred (OverflowException), or an argument passed to a method was incorrect (a class derived from ArgumentException). However, because of the context in which the exception occurred, you will know that this reveals some other underlying problem (for example, an overflow can only happen at that point in your code because a file you just read contains corrupt data). A catch block can more accurately describes the problem, thereby enabling exception code to throw another exception that more appropriately describes the problem, thereby enabling another catch block further along to deal with it more appropriately. In this case, it can also forward the original exception through a property implemented by Exception called InnerException, which simply contains a reference to any other related exception that was thrown — in case the ultimate handler routine needs this extra information.

Of course, an exception might occur inside a catch block. For example, you might normally read in a configuration file that contains detailed instructions for handling the error but it turns out that this file is not there.

## Handling Different Exceptions in Different Places

The second reason to have nested try blocks is so that different types of exceptions can be handled at different locations in your code. A good example of this is if you have a loop in which various exception conditions can occur. Some of these might be serious enough that you need to abandon the entire loop, whereas others might be less serious and simply require that you abandon that iteration and move on to the next iteration around the loop. You could achieve this by having a try block inside the loop, which handles the less serious error conditions, and an outer try block outside the loop, which handles the more serious error conditions. You will see how this works in the next exceptions example.

## USER-DEFINED EXCEPTION CLASSES

You are now ready to look at a second example that illustrates exceptions. This example, called SolicitColdCall, contains two nested try blocks and illustrates the practice of defining your own custom exception classes and throwing another exception from inside a try block.

This example assumes that a sales company wants to increase its customer base. The company’s sales team is going to phone a list of people to invite them to become customers, a practice known in sales jargon as cold-calling. To this end, you have a text file available that contains the names of the people to be cold-called. The file should be in a well-defined format in which the first line contains the number of people in the file and each subsequent line contains the name of the next person. In other words, a correctly formatted file of names might look like this:

```
George Washington
Benedict Arnold
John Adams
Thomas Jefferson
```

This version of cold-calling is designed to display the name of the person on the screen (perhaps for the salesperson to read). That is why only the names and not the phone numbers of the individuals are contained in the file.

For this example, your program will ask the user for the name of the file and then simply read it in and display the names of people. That sounds like a simple task, but even so a couple of things can go wrong and require you to abandon the entire procedure:

- The user might type the name of a file that does not exist. This will be caught as a FileNotFoundException.
- The file might not be in the correct format. There are two possible problems here. One, the first line of the file might not be an integer. Two, there might not be as many names in the file as the first line of the file indicates. In both cases, you want to trap this oddity as a custom exception that has been written especially for this purpose, ColdCallFileFormatException.

There is something else that can go wrong that, while not causing you to abandon the entire process, will mean you need to abandon a person's name and move on to the next name in the file (and therefore trap it by an inner try block). Some people are spies working for rival sales companies, so you obviously do not want to let these people know what you are up to by accidentally phoning one of them. For simplicity, assume that you can identify who the spies are because their names begin with B. Such people should have been screened out when the data file was first prepared, but just in case any have slipped through, you need to check each name in the file and throw a SalesSpyFoundException if you detect a sales spy. This, of course, is another custom exception object.

Finally, you will implement this example by coding a class, ColdCallFileReader, which maintains the connection to the cold-call file and retrieves data from it. You will code this class in a very safe way, which means that its methods will all throw exceptions if they are called inappropriately—for example, if a method that reads a file is called before the file has even been opened. For this purpose, you will write another exception class, UnexpectedException.

## Catching the User-Defined Exceptions

Let's start with the Main method of the SolicitColdCall sample, which catches your user-defined exceptions. Note that you need to call up file-handling classes in the System.IO namespace as well as the System namespace (code file SolicitColdCall/Program.cs):

```
using System;
using System.IO;

namespace Wrox.ProCSharp.ErrorsAndExceptions
{
    class Program
    {
        static void Main()
        {
            Console.Write("Please type in the name of the file " +
                "containing the names of the people to be cold called > ");
            string fileName = Console.ReadLine();
            var peopleToRing = new ColdCallFileReader();
            try
            {
                peopleToRing.Open(fileName);
                for (int i = 0; i < peopleToRing.NPeopleToRing; i++)
                    peopleToRing.ProcessNextPerson();
            }
```
