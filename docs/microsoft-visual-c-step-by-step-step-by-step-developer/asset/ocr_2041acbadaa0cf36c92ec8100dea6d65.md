![](bbox=[0.22, 0.05, 0.92, 0.5])

+   8. Close the GraphDemo application and return to Visual Studio.

So, how do you indicate that a task has been canceled rather than allowed to run to completion? The answer lies in the CancellationToken object passed as a parameter to the method that the task is running.

The CancellationToken class provides a method called ThrowIfCancellationRequested. This method tests the IsCancellationRequested property of a cancellation token. If it is true, the method throws an OperationCanceledException exception and aborts the method if that task is running.

The application that started the thread should be prepared to catch and handle this exception, but this leads to another dilemma: if a task terminates by throwing an exception, it actually reverts to the Faulted state. This is true even if the exception is an OperationCanceledException exception. A task enters the Canceled state only if it is canceled without throwing an exception. So, how does a task throw an OperationCanceledException without it being treated as an exception?