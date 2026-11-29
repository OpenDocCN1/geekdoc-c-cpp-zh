
```csharp
class UsingExceptions
{
   static void Main()
   {
      // Case 1: No exceptions occur in called method
      Console.WriteLine("Calling DoesNotThrowException");
      DoesNotThrowException();

      // Case 2: Exception occurs and is caught in called method
      Console.WriteLine("\nCalling ThrowExceptionWithCatch");
      ThrowExceptionWithCatch();

      // Case 3: Exception occurs, but is not caught in called method
      // because there is no catch block.
      Console.WriteLine("\nCalling ThrowExceptionWithoutCatch");

      // call ThrowExceptionWithoutCatch
      try
      {
         ThrowExceptionWithoutCatch();
      }
      catch
      {
         Console.WriteLine(
            "Caught exception from ThrowExceptionWithoutCatch in Main");
      }

      // Case 4: Exception occurs and is caught in called method,
      // then rethrown to caller.
      Console.WriteLine("\nCalling ThrowExceptionCatchRethrow");

      // call ThrowExceptionCatchRethrow
      try
      {
         ThrowExceptionCatchRethrow();
      }
      catch
      {
         Console.WriteLine(
            "Caught exception from ThrowExceptionCatchRethrow in Main");
      }
   }

   // no exceptions thrown
   static void DoesNotThrowException()
   {
      // try block does not throw any exceptions
      try
      {
         Console.WriteLine("In DoesNotThrowException");
      }
      catch
      {
59 Console.WriteLine("This catch never executes");
60 }
      finally
      {
61 Console.WriteLine("finally executed in DoesNotThrowException");
62 }
      }
   }

   // throws exception and catches it locally
   static void ThrowExceptionWithCatch()
   {
      // try block throws exception
      try
      {
         Console.WriteLine("In ThrowExceptionWithCatch");
         throw new Exception("Exception in ThrowExceptionWithCatch");
      }
      catch (Exception exceptionParameter)
      {
         Console.WriteLine($"Message: {exceptionParameter.Message}");
      }
      finally
      {
         Console.WriteLine(
            "finally executed in ThrowExceptionWithCatch");
      }

      Console.WriteLine("End of ThrowExceptionWithCatch");
   }

   // throws exception and does not catch it locally
   static void ThrowExceptionWithoutCatch()
   {
      // throw exception, but do not catch it
      try
      {
         Console.WriteLine("In ThrowExceptionWithoutCatch");
         throw new Exception("Exception in ThrowExceptionWithoutCatch");
      }
      finally
      {
         Console.WriteLine(
            "finally executed in ThrowExceptionWithoutCatch");
      }
      // unreachable code; logic error

      Console.WriteLine("End of ThrowExceptionWithoutCatch");
   }

   // throws exception, catches it and rethrows it
   static void ThrowExceptionCatchRethrow()
   {
      // try block throws exception
      try
      {
         Console.WriteLine("In ThrowExceptionCatchRethrow");
         throw new Exception("Exception in ThrowExceptionCatchRethrow");
      }
      catch (Exception exceptionParameter)
      {
         Console.WriteLine("Message: " + exceptionParameter.Message);

         // rethrow exception for further processing
         throw;
      }
      finally
      {
         Console.WriteLine(
            "Finally executed in ThrowExceptionCatchRethrow");
      }

      // unreachable code; logic error
      Console.WriteLine("End of ThrowExceptionCatchRethrow");
   }
}
```

Fig. 13.4 | finally blocks always execute, even when no exception occurs. (Part 2 of 4)

Calling DoesNotThrowException
In DoesNotThrowException
Finally executed in DoesNotThrowException
End of DoesNotThrowException

Calling ThrowExceptionWithCatch
In ThrowExceptionWithCatch
Message: Exception in ThrowExceptionWithCatch
finally executed in ThrowExceptionWithCatch
End of ThrowExceptionWithCatch

Calling ThrowExceptionWithoutCatch
In ThrowExceptionWithoutCatch
finally executed in ThrowExceptionWithoutCatch
Caught exception from ThrowExceptionWithoutCatch in Main

Calling ThrowExceptionCatchRethrow
In ThrowExceptionCatchRethrow
Message: Exception in ThrowExceptionCatchRethrow
finally executed in ThrowExceptionCatchRethrow
Caught exception from ThrowExceptionCatchRethrow in Main

Fig. 13.4 | finally blocks always execute, even when no exception occurs. (Part 4 of 4)

Line 12 of Main invokes method DoesNotThrowException. This method's try block outputs a message (line 55). Because the try block does not throw any exceptions, program control ignores the catch block (lines 57–60) and executes the finally block (lines 61–64), which outputs a message. At this point, program control continues with the first statement after the close of the finally block (line 66), which outputs a message indicating that the end of the method has been reached. Then program control returns to Main.

## 13.5.3 Throwing Exceptions Using the throw Statement

Line 16 of Main invokes method ThrowExceptionWithCatch (lines 70–89), which begins in its try block (lines 73–77) by outputting a message. Next, the try block creates an Exception object and uses a throw statement to throw it (line 76). Executing the throw statement indicates that a problem has occurred in the code. As you’ve seen in earlier chapters, you can throw exceptions by using the throw statement. Just as with exceptions thrown by the Framework Class Library’s methods and the CLR, this indicates to client apps that an error has occurred. A throw statement specifies an object to be thrown. The operand of a throw statement can be of type Exception or of any type derived from it.

The string passed to the constructor becomes the exception object’s error message. When a throw statement in a try block executes, the try block exits immediately, and program control continues with the first matching catch block (lines 78–81) following the try block. In this example, the type thrown (Exception) matches the type specified in the catch, so line 80 outputs a message indicating the exception that occurred. Then, the finally block (lines 82–86) executes and outputs a message. At this point, program control continues with the first statement after the close of the finally block (line 88), which outputs a message indicating that the end of the method has been reached. Program control then returns to Main. In line 80, we use the exception object’s Message property to retrieve the error message associated with the exception (i.e., the message passed to the Exception constructor). Section 13.7 discusses several properties of class Exception.

Lines 23–31 of Main define a try statement in which Main invokes method ThrowExceptionWithoutCatch (lines 92–108). The try block enables Main to catch any exceptions thrown by ThrowExceptionWithoutCatch. The try block in lines 95–99 of ThrowExceptionWithoutCatch begins by outputting a message. Next, the try block throws an Exception (line 98) and exits immediately.

Normally, program control would continue at the first catch following this try block. However, this try block does not have any catch blocks. Therefore, the exception is not caught in method ThrowExceptionWithoutCatch. Program control proceeds to the finally block (lines 100–104), which outputs a message. At this point, program control returns to Main in search of an appropriate catch block—any statements appearing after the finally block (e.g., line 107) do not execute. (In fact, the compiler issues a warning about this.) In this example, such statements could cause logic errors, because the exception thrown in line 98 is not caught. In Main, the catch block in lines 27–31 catches the exception and displays a message indicating that the exception was caught in Main.

## 13.5.4 Rethrowing Exceptions

Lines 38–46 of Main define a try statement in which Main invokes method ThrowExceptionCatchRethrow (lines 111–136). The try statement enables Main to catch any exceptions thrown by ThrowExceptionCatchRethrow. The try statement in lines 114–132 of ThrowExceptionCatchRethrow begins by outputting a message. Next, the try block throws an Exception (line 117). The try block exits immediately, and program control
