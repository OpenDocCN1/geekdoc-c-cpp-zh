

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

图 13.4 | finally 块始终执行，即使未发生异常。（第 2 部分，共 4 部分）

调用 DoesNotThrowException
在 DoesNotThrowException 中
在 DoesNotThrowException 中执行了 finally
DoesNotThrowException 结束

调用 ThrowExceptionWithCatch
在 ThrowExceptionWithCatch 中
消息：Exception in ThrowExceptionWithCatch
在 ThrowExceptionWithCatch 中执行了 finally
ThrowExceptionWithCatch 结束

调用 ThrowExceptionWithoutCatch
在 ThrowExceptionWithoutCatch 中
在 ThrowExceptionWithoutCatch 中执行了 finally
在 Main 中捕获了来自 ThrowExceptionWithoutCatch 的异常

调用 ThrowExceptionCatchRethrow
在 ThrowExceptionCatchRethrow 中
消息：Exception in ThrowExceptionCatchRethrow
在 ThrowExceptionCatchRethrow 中执行了 finally
在 Main 中捕获了来自 ThrowExceptionCatchRethrow 的异常

图 13.4 | finally 块始终执行，即使未发生异常。（第 4 部分，共 4 部分）

Main 的第 12 行调用方法 DoesNotThrowException。该方法的 try 块输出一条消息（第 55 行）。因为 try 块未抛出任何异常，程序控制忽略 catch 块（第 57–60 行）并执行 finally 块（第 61–64 行），该块输出一条消息。此时，程序控制继续执行 finally 块结束后的第一条语句（第 66 行），该语句输出一条消息，指示已到达方法末尾。然后程序控制返回到 Main。

## 13.5.3 使用 throw 语句抛出异常

Main 的第 16 行调用方法 ThrowExceptionWithCatch（第 70–89 行），该方法在其 try 块（第 73–77 行）中首先输出一条消息。接下来，try 块创建一个 Exception 对象并使用 throw 语句抛出它（第 76 行）。执行 throw 语句表示代码中发生了问题。如前几章所示，可以使用 throw 语句抛出异常。与框架类库方法和 CLR 抛出的异常一样，这向客户端应用指示已发生错误。throw 语句指定要抛出的对象。throw 语句的操作数可以是 Exception 类型或任何从其派生的类型。

传递给构造函数的字符串成为异常对象的错误消息。当 try 块中的 throw 语句执行时，try 块立即退出，程序控制继续执行 try 块后的第一个匹配的 catch 块（第 78–81 行）。在此示例中，抛出的类型（Exception）与 catch 中指定的类型匹配，因此第 80 行输出一条消息，指示发生的异常。然后，finally 块（第 82–86 行）执行并输出一条消息。此时，程序控制继续执行 finally 块结束后的第一条语句（第 88 行），该语句输出一条消息，指示已到达方法末尾。程序控制随后返回到 Main。在第 80 行，我们使用异常对象的 Message 属性来检索与异常关联的错误消息（即传递给 Exception 构造函数的消息）。第 13.7 节讨论了 Exception 类的几个属性。

Main 的第 23–31 行定义一个 try 语句，其中 Main 调用方法 ThrowExceptionWithoutCatch（第 92–108 行）。try 块使 Main 能够捕获由 ThrowExceptionWithoutCatch 抛出的任何异常。ThrowExceptionWithoutCatch 中第 95–99 行的 try 块首先输出一条消息。接下来，try 块抛出一个 Exception（第 98 行）并立即退出。

通常，程序控制将在该 try 块后的第一个 catch 处继续。但是，此 try 块没有任何 catch 块。因此，异常未在方法 ThrowExceptionWithoutCatch 中捕获。程序控制继续执行 finally 块（第 100–104 行），该块输出一条消息。此时，程序控制返回到 Main 以查找合适的 catch 块——finally 块后出现的任何语句（例如，第 107 行）均不执行。（实际上，编译器会就此发出警告。）在此示例中，此类语句可能导致逻辑错误，因为第 98 行抛出的异常未被捕获。在 Main 中，第 27–31 行的 catch 块捕获异常并显示一条消息，指示异常已在 Main 中捕获。

## 13.5.4 重新抛出异常

Main 的第 38–46 行定义一个 try 语句，其中 Main 调用方法 ThrowExceptionCatchRethrow（第 111–136 行）。try 语句使 Main 能够捕获由 ThrowExceptionCatchRethrow 抛出的任何异常。ThrowExceptionCatchRethrow 中第 114–132 行的 try 语句首先输出一条消息。接下来，try 块抛出一个 Exception（第 117 行）。try 块立即退出，程序控制

