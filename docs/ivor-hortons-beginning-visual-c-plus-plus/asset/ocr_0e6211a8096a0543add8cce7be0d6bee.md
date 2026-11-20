whereas Debug functions are not. Thus you can use Debug class functions when you are just debugging your code, and Trace class functions when you want to obtain Trace information in release versions of your code for performance monitoring or diagnostic and maintenance purposes. You also have control over whether the compile includes trace code in your program.

Because the functions and other members in the Debug and Trace classes are identical, I’ll just describe the capability in terms of the Debug class.

# Generating Output

You can produce output using the Debug :WriteLine() and Debug :Write() functions that write messages to an output destination; the difference between these two functions is that the WriteLine() function writes a newline character after the output whereas the Write() function does not. They both come in four overloaded versions; I’ll use the Write() function as the example, but WriteLine() versions have the same parameter lists:

| FUNCTION | DESCRIPTION |
|---|---|
| Debug :Write( String^ message) | Writes message to the output destination. |
| Debug :Write( String^ message, String^ category) | Writes category followed by message to the output destination. A category name is used to organize the output. |
| Debug :Write( Object^ value) | Writes the string returned by value->ToString() to the output destination. |
| Debug :Write( Object^ value, String^ category) | Writes category followed by the string returned by value->ToString() to the output destination. |

The WriteIf() and WriteLineIf() are conditional versions of the Write() and WriteLine() functions in the Debug class:

| FUNCTION | DESCRIPTION |
|---|---|
| Debug :WriteIf( bool condition, String^ message) | Writes message to the output destination if condition is true; otherwise, no output is produced. |
| Debug :WriteIf( bool condition, String^ message, String^ category) | Writes category followed by message to the output destination if condition is true; otherwise, no output is produced. |