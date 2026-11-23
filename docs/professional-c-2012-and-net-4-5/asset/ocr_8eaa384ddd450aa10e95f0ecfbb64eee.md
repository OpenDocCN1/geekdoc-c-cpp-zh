```
Console.WriteLine("All callers processed correctly");
}
catch(FileNotFoundException)
{
    Console.WriteLine("The file {0} does not exist", fileName);
}
catch(ColdCallFileFormatException ex)
{
    Console.WriteLine("The file {0} appears to have been corrupted",
        fileName);
    Console.WriteLine("Details of problem are: {0}", ex.Message);
    if (ex.InnerException != null)
    {
        Console.WriteLine(
            "Inner exception was: {0}", ex.InnerException.Message);
    }
}
catch(Exception ex)
{
    Console.WriteLine("Exception occurred:\n" + ex.Message);
}
finally
{
    peopleToRing.Dispose();
}
Console.ReadLine();
}
```

This code is a little more than just a loop to process people from the file. You start by asking the user for the name of the file. Then you instantiate an object of a class called ColdCallFileReader, which is defined shortly. The ColdCallFileReader class is the class that handles the file reading. Notice that you do this outside the initial try block—that’s because the variables that you instantiate here need to be available in the subsequent catch and finally blocks, and if you declared them inside the try block they would go out of scope at the closing curly brace of the try block, where the compiler would complain about.

In the try block, you open the file (using the ColdCallFileReader.Open method) and loop over all the people in it. The ColdCallFileReader.ProcessNextPerson method reads in and displays the name of the next person in the file, and the ColdCallFileReader.NPeopleTrying property indicates how many people should be in the file (obtained by reading the file’s first line). There are three catch blocks: one for FileNotFoundException, one for ColdCallFileFormatException, and one to trap any other .NET exceptions.

In the case of a FileNotFoundException, you display a message to that effect. Notice that in this catch block, the exception instance is not actually used at all. This catch block is used to illustrate the user-friendliness of the application. Exception objects generally contain technical information that is useful for developers, but not the sort of stuff you want to show to end users. Therefore, in this case you create a simpler message of your own.

For the ColdCallFileFormatException handler, you have done the opposite, specifying how to obtain fuller technical information, including details about the inner exception, if one is present.

Finally, if you catch any other generic exceptions, you display a user-friendly message, instead of letting any such exceptions fall through to the .NET runtime. Note that here you are not handling any other exceptions not derived from System.Exception, because you are not calling directly into non-.NET code.

The finally block is there to clean up resources. In this case, that means closing any open file — performed by the ColdCallFileReader.Dispose method.