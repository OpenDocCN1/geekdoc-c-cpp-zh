```
try
{
    await first;
    await second;
    duration.Text = $"Duration (ms): {watch.ElapsedMilliseconds}";
}
catch (OperationCanceledException oce)
{
    duration.Text = oce.Message;
    string message = $"Status of tasks is ({first.Status}, {second.Status})";
    ...
}
```

+   3. In the generateGraphData method, comment out the if statement that examines the IsCancellationRequested property of the CancellationToken object and add a statement that calls the ThrowIfCancellationRequested method, as shown here in bold:
+   
+   private void generateGraphData(byte[] data, int partitionStart, int partitionEnd, CancellationToken token)
+   {
+       ...
+       for (int x = partitionStart; x < partitionEnd; x++)
+       {
+           ...
+           for (double i = -p; i < p; i += 3)
+           {
+               ...
+               //if (token.IsCancellationRequested)
+               //{
+               //    return;
+               //}
+               token.ThrowIfCancellationRequested();
+               ...
+           }
+       }
+       ...
+   }

+   4. On the Debug menu, select Start Without Debugging.

+   5. In the Graph Demo window, select Plot Graph, wait for the graph to appear, and verify that the status of both tasks is reported as RanToCompletion and the graph is generated.

+   6. Select Plot Graph again, and then quickly select Cancel.
+   
+   If you're quick, the status of one or both tasks should be reported as Canceled, the duration TextBox control should display the text The operation was canceled, and the graph should be displayed with holes. If you weren't quick enough, repeat this step to try again. In the following image, one of the tasks actually completed, and the other was canceled. If you are sufficiently speedy, you should be able to see both tasks being canceled.