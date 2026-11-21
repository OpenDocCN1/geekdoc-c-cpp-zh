# Display the status of each task

+   1. In Visual Studio, in the Code and Text Editor window, find the getDataForGraph method.

+   2. Add the following code shown in bold to this method. These statements generate a string that contains the status of each task after they have finished running, and they display a message box containing this string.

```
private byte[] getDataForGraph(int dataSize)
{
    ...
    Task.WaitAll(first, second, third, fourth);

    String message = String.Format("Status of tasks is {0}, {1}, {2}, {3}",
        first.Status, second.Status, third.Status, fourth.Status);
    MessageBox.Show(message);
}
return data;
}
```

+   3. On the Debug menu, click Start Without Debugging.

+   4. In the GraphDemo window, click Plot Graph but do not click Cancel. Verify that the following message box appears, which reports that the status of the tasks is RanToCompletion (four times), and then click OK. Note that the graph appears only after you have clicked OK.

![](bbox=[0.195, 0.518, 0.585, 0.625])

+   5. In the GraphDemo window, click Plot Graph again and then quickly click Cancel.

Surprisingly, the message box that appears still reports the status of each task as RanToCompletion, even though the graph appears with holes. This is because although you sent a cancellation request to each task by using the cancellation token, the methods they were running simply returned. The .NET Framework runtime does not know whether the tasks were actually canceled or whether they were allowed to run to completion and simply ignored the cancellation requests.

+   6. Close the GraphDemo window, and return to Visual Studio.

So how do you indicate that a task has been canceled rather than allowed to run to completion? The answer lies in the CancellationToken object passed as a parameter to the method that the task is running. The CancellationToken class provides a method called ThrowIfCancellationRequested. This method tests the IsCancellationRequested property of a