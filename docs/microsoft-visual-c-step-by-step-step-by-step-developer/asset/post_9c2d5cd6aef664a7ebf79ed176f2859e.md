
The following code example shows the `SlowMethod` method implemented as an asynchronous method with the `async` modifier and `await` operators:

```
private async void SlowMethod()
{
    await doFirstLongRunningOperation();
    await doSecondLongRunningOperation();
    await doThirdLongRunningOperation();
    message.Text = "Processing Complete";
}
```

This method now looks remarkably similar to the original version, and that is the power of `async` and `await`. In fact, this magic is nothing more than an exercise in rewriting your code by the C# compiler. When the C# compiler encounters the `await` operator in an `async` method, it effectively reformats the operand that follows this operator as a task that runs on the same thread as the `async` method. The remainder of code is converted into a continuation that runs when the task completes, again running on the same thread. Now, because the thread that was running the `async` method was the thread running the user interface, it has direct access to the controls in the window, which means it can update them directly without routing them through the `Dispatcher` object.

Although this approach looks quite simple at first glance, keep the following points in mind to avoid some possible misconceptions:

- The `async` modifier does not signify that a method runs asynchronously on a separate thread. All it does is specify that the code in the method can be divided into one or more continuations. When these continuations run, they execute on the same thread as the original method call.

- The `await` operator specifies a point at which the C# compiler can split the code into a continuation. The `await` operator itself expects its operand to be an awaitable object. An `awaitable` object is a type that provides the `GetAwaiter` method, which returns an object that in turn provides methods for running code and waiting for it to complete. The C# compiler converts your code into statements that use these methods to create an appropriate continuation.

**Important** You can use the `await` operator only in a method marked with `async`. Outside an `async` method, the `await` keyword is treated as an ordinary identifier. (You can even create a variable called `await`, although this is not recommended.)

**Note** Prior to C# 7.1, the `Main` method could not be marked as `async`. This restriction has since disappeared. If you're running .NET 6.0 or later, you can tag `Main` as `async`, and use the `await` operator to run asynchronous methods. The `Main` method only terminates when the asynchronous methods complete.

In the current implementation of the `await` operator, the awaitable object it expects you to specify as the operand is a `Task` object. This means that you must make some modifications to the `doFirstLongRunningOperation`, `doSecondLongRunningOperation`, and `doThirdLongRunningOperation` methods. Specifically, each method must now create and run a `Task` object to perform its work and return a reference to this Task. The following example shows an amended version of the doFirstLongRunningOperation method:

```
private Task doFirstLongRunningOperation()
{
    Task t = Task.Run(() => /* original code for this method goes here */);
    return t;
}
```

It's also worth considering whether there are opportunities to break the work done by the doFirstLongRunningOperation method into a series of parallel operations. If so, you can divide the work into a set of Task operations, as described in Chapter 23. However, which of these Task objects should you return as the result of the method?

```
private Task doFirstLongRunningOperation()
{
    Task first = Task.Run(() => /* code for first operation */);
    Task second = Task.Run(() => /* code for second operation */);
    return ...; // Do you return first or second?
}
```

If the method returns first, the await operator in the SlowMethod will wait only for that Task operation to complete and not for the second one. Similar logic applies if the method returns second. The solution is to define the doFirstLongRunningOperation method with async and await each of the Task operations, as shown here:

```
private async Task doFirstLongRunningOperation()
{
    Task first = Task.Run(() => /* code for first operation */);
    Task second = Task.Run(() => /* code for second operation */);
    await first;
    await second;
}
```

Remember that when the compiler encounters the await operator, it generates code that waits for the item specified by the argument to complete with a continuation that runs the statements that follow. You can think of the value returned by the async method as a reference to the Task operation that runs this continuation. (This description is not completely accurate, but it's a good enough model for the purposes of this chapter.) So, the doFirstLongRunningOperation method creates and starts the tasks first and second running in parallel, the compiler reformats the await statements into code that waits for first to complete followed by a continuation that waits for second to finish, and the async modifier causes the compiler to return a reference to this continuation. Notice that because the compiler now determines the return value of the method, you no longer specify a return value yourself. (In fact, if you try to return a value, in this case, your code will not compile.)

> **Note** If you don't include an await statement in an async method, the method is simply a reference to a Task operation that performs the code in the body of the method. As a result, when you invoke the method, it doesn't actually run asynchronously. In this case, the compiler will warn you with the message, “This async method lacks await operators and will run synchronously.”

Tip. You can use the async modifier to prefix a delegate, making it possible to create delegates that incorporate asynchronous processing by using the await operator.

In the following exercise, you'll modify the GraphDemo application from Chapter 23 to generate the data for the graph by using an asynchronous method.

## To modify the GraphDemo application to use an asynchronous method

- 1. Using Microsoft Visual Studio 2022, open the GraphDemo solution, which is located in the \Microsoft Press\VCSBS\Chapter 24\GraphDemo folder in your Documents folder.

- 2. In Solution Explorer, expand the MainPage.xaml node and open the MainPage.xaml.cs file in the Code and Text Editor window.

- 3. In the MainPage class, locate the plotButton_Click method. The code in this method looks like this:

```
private void plotButton_Click(object sender, RoutedEventArgs e)
{
    try
    {
        Random rand = new Random();
        redValue = (byte)rand.Next(0xFF);
        greenValue = (byte)rand.Next(0xFF);
        blueValue = (byte)rand.Next(0xFF);
        tokenSource = new CancellationTokenSource();
        CancellationToken token = tokenSource.Token;

        int dataSize = bytesPerPixel * pixelWidth * pixelHeight;
        byte[] data = new byte[dataSize];

        Stopwatch watch = Stopwatch.StartNew();

        try
        {
            generateGraphData(data, 0, pixelWidth / 2, token);
            duration.Text = $"Duration (ms): {watch.ElapsedMilliseconds}";
        }
        catch (OperationCanceledException oce)
        {
            duration.Text = oce.Message;
        }
        duration.Text = $"Duration (ms): {watch.ElapsedMilliseconds}";

        WriteableBitmap graphBitmap = new WriteableBitmap(pixelWidth, pixelHeight);
        using (Stream pixelStream = graphBitmap.PixelBuffer.AsStream())
        {
            pixelStream.Seek(0, SeekOrigin.Begin);
            pixelStream.Write(data, 0, data.Length);
            graphBitmap.Invalidate();
        }
        graphImage.Source = graphBitmap;
    }
    catch (Exception ex)
    {
        MessageDialog msg = new MessageDialog("Exception", ex.Message);
        msg.ShowAsync();
    }
}
```

This is a simplified version of the application from the previous chapter. It invokes the generateGraphData method directly from the user interface thread and does not use Task objects to generate the data for the graph in parallel.

> **Note** If you reduced the size of the pixelWidth and pixelHeight fields in the exercises in Chapter 23 to save memory, do so again in this version before proceeding with the next step.

- 4. In the Visual Studio toolbar, make sure the platform is set to **x64**. Then, on the **Debug** menu, select **Start Without Debugging**.

- 5. In the GraphDemo window, select **Plot Graph**. While the data is being generated, select **Cancel**.

Notice that the user interface is completely unresponsive as the graph is being generated and displayed. This is because the plotButton_Click method performs all its work synchronously, including the generation of the data for the graph.

- 6. Close the GraphDemo application and return to Visual Studio.

- 7. In the Code and Text Editor window displaying the MainPage class, above the generateGraphData method, add a new private method called generateGraphDataAsync. This method should take the same list of parameters as the generateGraphData method, but it should return a Task object rather than a void. The method should also be marked with async and should look like this:

```
private async Task generateGraphDataAsync(byte[] data,
    int partitionStart, int partitionEnd,
    CancellationToken token)
{
}
```

> **Note** It's recommended practice to name asynchronous methods with the Async suffix.

- 8. In the generateGraphDataAsync method, add the statements shown here in bold.

```
private async Task generateGraphDataAsync(byte[] data, int partitionStart, int partitionEnd, CancellationToken token)
{
    Task task = Task.Run(() =>
        generateGraphData(data, partitionStart, partitionEnd, token));
    await task;
}
```
