```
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

```

Fig. 13.4 | finally blocks always execute, even when no exception occurs. (Part 2 of 4)