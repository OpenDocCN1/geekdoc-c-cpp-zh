```
catch (Exception e)
{
 Console.WriteLine(e.Message); }
 Console.ReadKey();
}
}
```

Output: 51 55 (it says that only 2 bytes are present in the file and there are their values)

Explanation/Analysis: (As you know, the default encoding scheme for the StreamWriter is UTF-8, which for characters in the ASCII range is the same, therefore for items in that number range, you can look either at a UTF-8 table or an ASCII table). We note that the output is 51 55. We can look at either a UTF-8 conversion table or an ASCII table to convert these. We find that 51 and 55 correspond to the characters 3 and 7 respectively...and what did we write? 37! What this means is that the StreamWriter writes the string representation of whatever we given it.

2. Write a program, using a StreamWriter, to store the number 289.57 into a file using a StreamWriter. Read back the contents into a byte array using a BinaryReader and explain the contents. (simply modify the solution code to the preceding exercise).

Output: 50 56 56 46 53 55 (it says that 6 bytes are present in the file and these are their values)

Explanation/Analysis: Looking at an ASCII table or at a UTF-8 table, we convert these bytes as follows: [2][8][9][.][5][7] ...in short the string representation of 289.57. Clearly it can be seen the value we gave was converted to a UTF-8 string and put into the file as in the preceding exercise.

3. Write a program, using a StreamWriter, to store the character '€' into a file using a StreamWriter. Read back the contents into a byte array using a BinaryReader and explain the contents. (simply modify the code for the preceding exercise).

Output: 226 130 172 (there are 3 bytes are present in the file and these are their values).

This converts to E2 82 AC (Hex).

Explanation/Analysis: A UTF-8 table has to be consulted to translate this sequence of characters (this is beyond the ASCII character range); the UTF-8 table will confirm that these 3 bytes are the UTF-8 representation of the character '€'. This exercise simply confirms that the default output encoding for a StreamWriter is UTF-8.

4. Write a program which uses a BinaryWriter to write the number 37 to a file. Read back the contents into a byte array using a BinaryReader and explain the contents.

```
using System;
using System.IO;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string dirName01 = "fstests";
            string fileName01 = "file_03.bin";
            try
            {
                Environment.CurrentDirectory = Environment.GetFolderPath(Environment.SpecialFolder.Desktop) +
                Path.DirectorySeparatorChar + dirName01;
                FileStream fs01 = new FileStream(fileName01, FileMode.Create, FileAccess.ReadWrite);
                BinaryWriter bw01 = new BinaryWriter(fs01);
                bw01.Write(37);
                bw01.Flush(); // Make sure it writes it.
                BinaryReader br01 = new BinaryReader(fs01);
```