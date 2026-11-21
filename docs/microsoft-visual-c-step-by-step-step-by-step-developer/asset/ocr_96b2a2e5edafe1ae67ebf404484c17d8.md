# To prevent an object from being disposed of more than once

+   1. Display the Calculator.cs file in the Code and Text Editor window.

+   2. Add a private Boolean field called dIsposed to the start of the Calculator class. Initialize the value of this field to false, as shown in bold in the following code:

```
class Calculator : IDisposable
{
   private bool disposed = false;
   ...
}
```

The purpose of this field is to track the state of this object and indicate whether the Dispose method has been invoked.

+   3. Modify the code in the Dispose method to display the message only if the dIsposed field is false. After displaying the message, set the dIsposed field to true, as shown here in bold:

```
public void Dispose()
{
   if ((this.disposed)
   {
      Console.WriteLine("Calculator being disposed");
   }
   this.disposed = true;
}
```

+   4. On the Debug menu, select Start Without Debugging. Notice that the program displays the following series of messages:

```
Calculator being created
120 / 15 = 8
Calculator being disposed
Program finishing
Calculator being finalized
```

The Calculator object is now discarded only once, but the finalizer is still running. Again, this is a waste; there's little point in running a finalizer for an object that's already released its resources.

+   5. In the console window, press Enter and return to Visual Studio 2022.

+   6. In the Calculator class, add the following statement shown in bold to the end of the Dispose method:

```
public void Dispose()
{
   if ((this.disposed)
   {
      Console.WriteLine("Calculator being disposed");
   }
   this.disposed = true;
   GC.SuppressFinalize(this);
}
```