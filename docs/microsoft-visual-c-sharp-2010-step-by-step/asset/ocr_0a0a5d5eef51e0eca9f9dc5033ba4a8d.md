+   - If you want to continue to the next chapter Keep Visual Studio 2010 running, and turn to Chapter 7.
+   - If you want to exit Visual Studio 2010 now On the File menu, click Exit. If you see a Save dialog box, click Yes and save the project.

# # Chapter 6 Quick Reference

| To | Do this |
| --- | --- |
| Catch a specific exception | Write a catch handler that catches the specific exception class. For example:
try
{
    ...
}
catch (FormatException fEx)
{
    ...
} |
| Ensure that integer arithmetic is always checked for overflow | Use the checked keyword. For example:
int number = Int32.MaxValue;
checked
{
    number++;
} |
| Throw an exception | Use a throw statement. For example:
throw new FormatException(source); |
| Catch all exceptions in a single catch handler | Write a catch handler that catches Exception. For example:
try
{
    ...
}
catch (Exception ex)
{
    ...
} |
| Ensure that some code will always be run, even if an exception is thrown | Write the code inside a finally block. For example:
try
{
    ...
}
finally
{
    // always run
} |