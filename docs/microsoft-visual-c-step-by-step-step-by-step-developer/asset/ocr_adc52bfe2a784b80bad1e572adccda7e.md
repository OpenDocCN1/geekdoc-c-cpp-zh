# Defining asynchronous methods that return values

So far, all the examples you've seen use a Task object to perform a piece of work that doesn't return a value. However, you also use tasks to run methods that calculate a result. To do this, you use the generic Task<TResult> class, where the type parameter, TResult, specifies the type of the result.

You create and start a Task<TResult> object in much the same way you do an ordinary Task object. The primary difference is that the code you execute should return a value. For example, the method named calculateValue shown in the code example that follows generates an integer result. To invoke this method by using a task, you create and run a Task<int> object. You obtain the value returned by the method by querying the Result property of the Task<int> object. If the task hasn't finished running the method and the result is not yet available, the Result property blocks the caller. This means that you don't have to perform any synchronization yourself, and you know that when the Result property returns a value, the task has completed its work.

```
```csharp
Task<int> calculateValueTask = Task.Run(() => calculateValue(...));
int calculatedData = calculateValueTask.Result; // Block until calculateValueTask completes
...
private int calculateValue(...)
{
    int someValue;
    // Perform calculation and populate someValue
    ...
    return someValue;
}
```
```

The generic Task<TResult> type is also the basis of the mechanism for defining asynchronous methods that return values. In previous examples, you saw that you implement asynchronous void methods by returning a Task. If an asynchronous method actually generates a result, it should return a Task<TResult> object. This is shown in the following example, which creates an asynchronous version of the calculateValue method:

```
```csharp
private async Task<int> calculateValueAsync(...)
{
    // Invoke calculateValue using a Task
    Task<int> generateResultTask = Task.Run(() => calculateValue(...));
    await generateResultTask;
    return generateResultTask.Result;
}
```
```

This method looks slightly confusing because the return type is specified as Task<int>, but the return statement actually returns an int. Remember that when you define an async method, the compiler performs some refactoring of your code, and it essentially returns a reference to Task that runs the continuation for the statement return generateResultTask. Result; The type of the expression returned by this continuation is int, so the return type of the method is Task<int>.

To invoke an asynchronous method that returns a value, use the await operator, like this:

```
```csharp
int result = await calculateValueAsync(...);
```
```

The await operator extracts the value from the Task object returned by the calculateValueAsync method, and in this case assigns it to the result variable.