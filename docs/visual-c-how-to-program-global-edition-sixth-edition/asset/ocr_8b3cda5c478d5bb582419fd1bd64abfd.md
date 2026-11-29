```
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
   // unreachable code; logic error
   {
   finally
   {
      Console.WriteLine(
         "Finally executed in ThrowExceptionCatchRethrow");
   }

   // any code placed here is never reached
   Console.WriteLine("End of ThrowExceptionCatchRethrow");
}
}
```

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

# Fig. 13.4 | finally blocks always execute, even when no exception occurs. (Part 4 of 4)

Line 12 of Main invokes method DoesNotThrowException. This method's try block outputs a message (line 55). Because the try block does not throw any exceptions, program