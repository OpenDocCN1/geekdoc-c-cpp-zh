
```csharp
{
    string dirName01 = "fstests";
    string fileName01 = "test_file_01.txt";
    try
    {
        Environment.CurrentDirectory =
        Environment.GetFolderPath(Environment.SpecialFolder.Desktop) +
        Path.DirectorySeparatorChar + dirName01;
        // In effect, change directory to the directory fstests
        FileStream fs01 = new FileStream(fileName01, FileMode.Open,
        FileAccess.Read,
        FileShare.None);
        fs01.Close();
    }
    catch (Exception e)
    {
        Console.WriteLine(e.Message);
    }
    Console.ReadKey();
}
```

## Observations

The code will throw an exception, because another program already has the file open. Our code was to check whether another application had this file already open; we implemented this check by attempting to get an exclusive lock on it.

The text of the exception will be something like “The process cannot access the file <file name> because it is being used by another process.”

## Notes

We had to use Microsoft Word for this experiment due to the way in which Notepad handles files that it has opened; Notepad appears to not hold an open FileStream on a file that it has opened, choosing rather to reacquire the FileStream later when it needs to write to disk.

- 18. In C#, how many bytes does a char occupy and why?

A char occupies two bytes.

A char is used to represent Unicode UTF-16 encoded characters and these occupy either 2 bytes (for each of the characters in the BMP) or 4 bytes each. If there is a need to support characters which require 4 bytes, then 2 chars (which take up a total of 4 bytes) will be used in such a case.

- 19. Open a FileStream on the file test_file_01.txt and print out the size of the file.
(If it does not have any data in it, using Notepad, type your name into it and count the number of characters (including spaces) that you’ve put into the file.)

```csharp
using System;
using System.IO;

namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string dirName01 = "fstests";
            string fileName01 = "test_file_01.txt";
            long length = 0;
            try
            {
                Environment.CurrentDirectory =
                Environment.GetFolderPath(Environment.SpecialFolder.Desktop) +
                Path.DirectorySeparatorChar + dirName01;
                // In effect, change directory to the directory fstests
                FileStream fs01 = new FileStream(fileName01, FileMode.Open);
                length = fs01.Length;
                fs01.Close();
                Console.WriteLine("The length is {0}", length);
            }
            catch (Exception e)
            {
                Console.WriteLine(e.Message);
            }
            Console.ReadKey();
        }
    }
}
```

## Expected Results

The reported length of this text file should equal the number of characters that you typed in (if the characters that you typed are in the ASCII space for your code page).

- 20. Given the fact that as noted earlier a char in C# is represented by two bytes, why is the length of the stream exactly the number of characters in the file and not twice that number?

The reason is clearly because this file was saved by Notepad in either ASCII or UTF-8 encoding; and for the characters entered, these all fit into the ASCII character set (or the first 127 character range of UTF-8) which only requires one byte per character for representation.

- 21. What are the advantages and disadvantages of the ASCII character set?

**Advantages:** The ASCII character set occupies less space. It only requires one byte per character.
**Disadvantages:** It cannot support more than a limited diversity of characters and is therefore unsuitable for multi-lingual data sets.

The relevance of these encoding exercises regarding character sets and byte encoding will become apparent later in this chapter. It is needful for you to be comfortable with the concepts of the size of and relationship between ASCII characters, the char type, Unicode characters and `char` `String` encoding in order to enjoy the exercises in this chapter.

- 22. What is the data type that the FileStream writes and reads in?

byte.

What this means is that FileStream natively “thinks” of the data passed to it as a stream of bytes, not as a stream of char, or any other type.

- 23. Copying the contents of one FileStream to another

Using the appropriate FileStream methods, copy the file `test_file_01.txt` to a new file named `test_file_02.txt` in the same directory.

Visually verify the creation of the new file and its contents.

```csharp
using System;
using System.IO;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string dirName01 = "fstests";
            string fileName01 = "test_file_01.txt";
            string fileName02 = "test_file_02.txt";
            try
            {
                Environment.CurrentDirectory =
                Environment.GetFolderPath(Environment.SpecialFolder.Desktop) +
                Path.DirectorySeparatorChar + dirName01;
                // In effect, change directory to the directory fstests
                FileStream fs01 = new FileStream(fileName01, FileMode.Open, FileAccess.Read);
                FileStream fs02 = new FileStream(fileName02, FileMode.Create, FileAccess.Write);
                fs01.CopyTo(fs02);
                Console.WriteLine("Copying done");
                fs01.Close();
                fs02.Close();
            }
            catch (Exception e)
            {
                Console.WriteLine(e.Message);
                Console.ReadKey();
            }
        }
    }
}
```

Use the FileStream.Write method to add the text "\nMary had a little lamb.\n" to file test_file_01.txt Write these out as a stream of ASCII characters rather than the default UTF-16 that C# uses. Use Notepad to view the resulting file.

Hint: Encoding.ASCII.GetBytes(string01)

```csharp
using System;
using System.IO;
using System.Text;

namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string dirName01 = "fstests";
            string fileName01 = "test_file_01.txt";
            string newline = Environment.NewLine;
            string string01 = newline + "Mary had a little lamb" + newline;

            // Convert the string to a byte Array with an encoding type of ASCII.
            // byte[] byteArray01 = Encoding.ASCII.GetBytes(string01);

            try
            {
                Environment.CurrentDirectory =
                    Environment.GetFolderPath(Environment.SpecialFolder.Desktop) +
                    Path.DirectorySeparatorChar + dirName01;

                // In effect, change directory to the directory fstests
                FileStream fs01 = new FileStream(fileName01, FileMode.Append, FileAccess.Write);
                fs01.Write(byteArray01, 0, byteArray01.Length);
                fs01.Close();
            }
            catch (Exception e)
            {
                Console.WriteLine(e.Message);
                Console.ReadKey();
            }
        }
    }
}
```

Read in all the contents of the file test_file_01.txt, convert them to a string and print them out.

```csharp
using System;
using System.IO;
using System.Text;

namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string dirName01 = "fstests";
            string fileName01 = "test_file_01.txt";
            string string01; // To get the data from the file
            byte[] byteArray01;
            try
            {
                Environment.CurrentDirectory =
                Environment.GetFolderPath(Environment.SpecialFolder.Desktop) +
                Path.DirectorySeparatorChar + dirName01;
                FileStream fs01 = new FileStream(fileName01, FileMode.Open,
                FileAccess.ReadWrite);
                byteArray01 = new byte[fs01.Length];
                fs01.Read(byteArray01, 0, (int)fs01.Length);
                //We wrote it out in ASCII so we now convert it from ASCII to a string
                string01 = Encoding.ASCII.GetString(byteArray01);
                Console.WriteLine("The file contents are:\n{0}", string01);
                fs01.Close();
            }
            catch (Exception e)
            {
                Console.WriteLine(e.Message);
            }
            Console.ReadKey();
        }
    }
}
```

Note: with respect to the first highlighted line in the solution, it is because we know that this particular file that is being read occupies less space than an int (which is what FileStream.Read takes as parameter) and is quite a small file that we were able to cast the file length to an int and direct that the read be done in one go. Normally, you should read the file chunk by chunk in a loop until you read all of its contents. The reason for this chunk by chunk reading is that there is a risk that the disk might not necessarily return the whole file to you in one go and therefore you have to ask the disk (via Read) for what you want, check what you have been given and if they don't match, keep asking until you get everything requested.

- 26. Rewrite the solution to the exercise above, this time however, reading the file in safely, chunk by chunk. Presume that the file size fits into an integer.

Hint: <FileStream>.Read(byte[] array, int offset, int count)

```csharp
using System;
using System.IO;
using System.Text;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string dirName01 = "fstests";
            string fileName01 = "test_file_01.txt";
            string string01; // To get the data from the file
            byte[] byteArray01;
            try
            {
                Environment.CurrentDirectory =
                Environment.GetFolderPath(Environment.SpecialFolder.Desktop) +
                Path.DirectorySeparatorChar + dirName01;
                FileStream fs01 = new FileStream(fileName01, FileMode.Open,
                FileAccess.ReadWrite);
                byteArray01 = new byte[(int)fs01.Length];
```
