```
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
    Console.WriteLine("The file contents are:\n\0", string01);
    fs01.Close();
}
catch (Exception e)
{
    Console.WriteLine(e.Message);
}
Console.ReadKey();
}
```

Note: with respect to the first highlighted line in the solution, it is because we know that this particular file that is being read occupies less space than an int (which is what FileStream.Read takes as parameter) and is quite a small file that we were able to cast the file length to an int and direct that the read be done in one go. Normally, you should read the file chunk by chunk in a loop until you read all of its contents. The reason for this chunk by chunk reading is that there is a risk that the disk might not necessarily return the whole file to you in one go and therefore you have to ask the disk (via Read) for what you want, check what you have been given and if they don't match, keep asking until you get everything requested.

26. Rewrite the solution to the exercise above, this time however, reading the file in safely, chunk by chunk. Presume that the file size fits into an integer.
Hint: <FileStream>.Read(byte[] array, int offset, int count)

```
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