# Chapter 35. File Streams II: A Finer Look at File I/O

This chapter is written with the intent to ensure that the reader has an even deeper understanding of exactly what is written to disk when files are written, taking encoding into account. This chapter builds on the immediately preceding chapter.

In order to understand and appreciate this chapter, the reader needs to have worked through Chapter 33. Character Encoding as well as Chapter 34. File Streams I.

Key classes utilized in this chapter include FileStream, BinaryReader, BinaryWriter, StreamReader, StreamWriter and Encoding.

```
1. Write a program which will save the integer value 37 to a file using a StreamWriter and the default encoding of a StreamWriter (UTF-8). Use FileMode.Create. Read back the contents into a byte array using a BinaryReader and explain the contents.

(A BinaryReader is being used because we want to look at the exact bytes written to disk, and BinaryReader is the correct class for such operations).

using System;
using System.IO;

namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string dirName01 = "ftests";
            // directory for output on the desktop. Must already exist.
            string fileName01 = "file_03.bin";
            try
            {
                Environment.CurrentDirectory =
                    Environment.GetFolderPath(Environment.SpecialFolder.Desktop)
                    + Path.DirectorySeparatorChar + dirName01;
                FileStream fs01 = new FileStream(fileName01, FileMode.Create,
                    FileAccess.ReadWrite);
                StreamWriter sw01 = new StreamWriter(fs01);
                sw01.Write(37);
                sw01.Flush(); // Make sure it writes it to disk before we go read it.
                BinaryReader br01 = new BinaryReader(fs01);
                br01.BaseStream.Seek(0, SeekOrigin.Begin); // back to the start of the stream
                // Now read it in as a string of bytes
                byte[] byteArray = br01.ReadBytes((int)fs01.Length);
                // We cast to int only because we know it is a short file
                Console.WriteLine("The number of bytes read = {0}", byteArray.Length);
                Console.WriteLine("The bytes are:"); // Now write the bytes out
                for (int x = 0; x < byteArray.Length; x++)
                    Console.Write(byteArray[x]);
                Console.WriteLine(" ");
                br01.Close(); // This also closes the underlying stream.
            }
        }
    }
}
```