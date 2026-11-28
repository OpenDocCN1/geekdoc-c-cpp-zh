Main is not. In casual conversation, C# programmers will use both *method* or *function* interchangeably (with *method* being more common) and only get formal or specific when the distinction matters. For example, somebody might say, "I don't think that should be a local function. I think it should be an actual method."

A local function can live anywhere within its containing method. You could put them at the top, above your other statements, at the bottom, after all your other statements, somewhere in the middle, or scattered across the method. The compiler doesn't care where they go. The compiler extracts them and gives them slightly different names behind the scenes, so it doesn't care about the ordering. Since they can go anywhere, use that to your advantage, and put them in the place that makes the code most understandable. For our main method, I feel it makes the most sense to put these after everything else, so that is what I will do in this book.

# CALLING A METHOD

Our code above defined a **CountToTen** method but didn't put it to use. Let's fix that. We've called methods before, like **Console.WriteLine**, so the syntax should be familiar:

```
CountToTen();

void CountToTen()
{
    for (int current = 1; current <= 10; current++)
    {
        Console.WriteLine(current);
    }
}
```

The most notable difference is that we didn't put a class name first, as we've done with **Console.WriteLine**. Since **CountToTen** lives in our main method, we can refer to it without any qualifiers from anywhere in the main method.

Let's take a moment to consider how this code runs. When this main method begins, it encounters the call to **CountToTen**. Your program notes where it was in the main method, jumps over to the **CountToTen** method, and runs the instructions it finds there (the **for** loop). After running the loop to completion, the flow of execution hits the end of **CountToTen**, looks back at the notes it made about where it came from, and returns to that place, resuming execution back in the main method. In this case, there are no more statements to run, and the main method ends, finishing the program.

Notably, just because the definition of **CountToTen** lives at the end of the method does not mean it will get called then. Only an actual method call will cause the end of the method to run. A definition alone is not sufficient for that.

We can, of course, call our new method more than once. Reusing code is a key reason for methods in the first place:

```
CountToTen();
CountToTen();

void CountToTen()
{
    for (int current = 1; current <= 10; current++)
    {
        Console.WriteLine(current);
    }
}
```