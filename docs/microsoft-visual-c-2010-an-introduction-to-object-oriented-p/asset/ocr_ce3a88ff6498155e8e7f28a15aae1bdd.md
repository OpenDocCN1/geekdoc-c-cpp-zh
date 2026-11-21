The statement that does the actual work in this program is in the middle of the figure: System.Console.WriteLine("This is my first C# program");

The statement ends with a semicolon because all C# statements do.

The text “This is my first C# program” is a literal string of characters—that is, a series of characters that will be used exactly as entered. Any literal string in C# appears between double quotation marks.

The string “This is my first C# program” appears within parentheses because the string is an argument to a method, and arguments to methods always appear within parentheses. Arguments represent information that a method needs to perform its task. For example, if making an appointment with a dentist’s office was a C# method, you would write the following:

MakeAppointment("September 10", "2 p.m.");

Accepting and processing a dental appointment is a method that consists of a set of standard procedures. However, each appointment requires different information—the date and time—and this information can be considered the arguments of the MakeAppointment() method. If you make an appointment for September 10 at 2 p.m., you expect different results than if you make one for September 9 at 8 a.m. or December 25 at midnight. Likewise, if you pass the argument “Happy Holidays” to a method, you will expect different results than if you pass the argument “This is my first C# program”.

Within the statement System.Console.WriteLine("This is my first C# program");, the method to which you are passing the argument string “This is my first C# program” is named WriteLine(). The WriteLine() method displays output on the screen and positions the cursor on the next line, where additional output might be displayed subsequently.

Within the statement System.Console.WriteLine("This is my first C# program");, Console is a class that contains the WriteLine() method. Of course, not all classes have a WriteLine() method (for instance, you can not write a line to a computer’s mouse, an Automobile, or a Dog), but the creators of C# assumed that you frequently would want to display output on the screen at your terminal. For this reason, the Console class was created and endowed with the method named WriteLine(). Soon, you will create your own C# classes and endow them with your own methods.

Within the statement System.Console.WriteLine("This is my first C# program");, System is a namespace. A namespace is a construct that acts like a container to provide a way to group similar

![](bbox=[0.72, 0.29, 0.77, 0.35])

Although a string can be an argument to a method, not all arguments are strings. In this book, you will see and write methods that accept many other types of data.

![](bbox=[0.72, 0.49, 0.77, 0.55])

The Write() method is very similar to the WriteLine() method. With WriteLine(), the cursor is moved to the following line after the message is displayed. With Write(), the cursor does not advance to a new line; it remains on the same line as the output.

![](bbox=[0.72, 0.77, 0.77, 0.83])

The C# programming language is case sensitive. Thus, WriteLine() refers to a completely different method than WriteLine().