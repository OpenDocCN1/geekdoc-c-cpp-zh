In short, a long-running task needs to happen, but we want to be notified when it finishes instead of stopping all work while waiting.

# A Sample Problem

We'll use the following problem to illustrate the key points in this level. Suppose we want to run a computation at a space base on Jupiter's moon Europa. It takes time to transmit through space, so we don't want to hold up other work while this happens. Here is some code that represents this task, done synchronously:

```
int result = AddOnEuropa(2, 3);
Console.WriteLine(result);

int AddOnEuropa(int a, int b)
{
    Thread.Sleep(3000); // Simulate light delay. It should be far longer!
    return a + b;
}
```

This program is time-consuming but has one thing going for it: it is easy to understand. Keep this simplicity in mind as we explore various asynchronous solutions below.

# THREADS AND CALLBACKS

Before we get to the best solution, let's consider a couple of solutions we could do with the knowledge we already have. These other solutions help us understand the final solution.

We could put this work on a separate thread, as we saw in the previous level. The following code uses several advanced C# features, but it is about as concise as we can get with threads:

```
int result = 0;
Thread thread = new Thread(() => result = AddOnEuropa(2, 3));

thread.Start();

// Do other work here

thread.Join();

Console.WriteLine(result);
```

This code uses delegates, lambdas, and closures (covered in an optional Side Quest section).

Even though I have gone to great lengths to simplify this code, it is still far uglier than the synchronous version. Plus, this still has a problem: we don't know when it gets done! That comment line is hiding stuff. If it hides less than three seconds of work, we'll still be waiting at the Join. If it does more than three seconds of work, it will delay showing the results.

Another approach would be to give the long-running operation a delegate to invoke when it completes. A delegate like this is known as a callback:

```
AddOnEuropa(2, 3, result => Console.WriteLine(result));

void AddOnEuropa(int a, int b, Action<int> callback)
{
    Thread thread = new Thread(() =>
    {
        Thread.Sleep(3000);
```