# Task 3: Modify the program to read and echo text until end-of-file is detected

1. In the `Main` method, modify the statement and comment shown in bold in the following code example, which reads a line of text from the keyboard.

```
static void Main(string[] args)
{
    // Buffer to hold a line as it is read in
    string line;

    // Loop until no more input (Ctrl-Z in a console, or end-of-file)
    while ((line = Console.ReadLine()) != null)
    {
    }

    // Write the results out to the console window
    Console.WriteLine(line);
}
```

This code incorporates the statement into a `while` loop that repeatedly reads text from the keyboard until the `Console.ReadLine` method returns a `null` value (this happens when the `Console.ReadLine` method detects the end of a file, or the user types CTRL-Z).

2. Move the `Console.WriteLine` statement into the body of the `while` loop as shown in bold in the following code example. This statement echoes each line of text that the user has entered.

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

3. Build the application:

+   • On the Build menu, click Build Solution. Correct any errors.