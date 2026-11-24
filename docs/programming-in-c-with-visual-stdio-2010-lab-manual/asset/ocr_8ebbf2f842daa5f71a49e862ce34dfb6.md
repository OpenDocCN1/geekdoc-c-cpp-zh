```
}
// Write the results out to the console window
// Console.WriteLine(line);
}
```

This code incorporates the statement into a **while** loop that repeatedly reads text from the keyboard until the `Console.ReadLine` method returns a null value (this happens when the `Console.ReadLine` method detects the end of a file, or the user types CTRL+Z).

+   2. Move the `Console.WriteLine` statement into the body of the **while** loop as shown in bold in the following code example. This statement echoes each line of text that the user has entered.

```
static void Main(string[] args)
{
    // Buffer to hold a line as it is read in
    string line;

    // Loop until no more input (Ctrl-Z in a console, or end-of-file)
    while ((line = Console.ReadLine()) != null)
    {
        // Write the results out to the console window
        Console.WriteLine(line);
    }
}
```

+   3. Build the application.

+   4. Run the application and verify that it works as expected. You should be able to repeatedly enter lines of text and see those lines echoed to the console. The application should only stop when you press CTRL+Z.

# Task 4: Add code to format the data and display it

+   1. In the body of the **while** loop, add the statement and comment shown in bold before the `Console.WriteLine` statement in the following code example.

```
static void Main(string[] args)
{
    // Buffer to hold a line as it is read in
    string line;

    // Loop until no more input (Ctrl-Z in a console, or end-of-file)
    while ((line = Console.ReadLine()) != null)
    {

```