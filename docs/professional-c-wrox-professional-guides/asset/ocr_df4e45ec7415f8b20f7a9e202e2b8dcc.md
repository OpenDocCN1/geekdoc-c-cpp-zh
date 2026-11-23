```
bool changeNumberForID(const string& inFileName, int inID,
                       const string& inNewNumber)
{
   fstream ioData(inFileName.c_str());
   if (!ioData)
   {
      cerr << "Error while opening file " << inFileName << endl;
      return false;
   }
   // Loop until the end of file
   while (ioData.good())
   {
      int id;
      string number;
      // Read the next ID.
      ioData >> id;
      // Check to see if the current record is the one being changed.
      if (id == inID)
      {
         // Seek to the current read position
         ioData.seekp(ioData.tellg());
         // Output a space, then the new number.
         ioData << " * " << inNewNumber;
         break;
      }
      // Read the current number to advance the stream.
      ioData >> number;
   }
   return true;
}
```

*Code snippet from Bidirectional\\Bidirectional.cpp*

Of course, an approach like this will work properly only if the data is of a fixed size. When the preceding program switched from reading to writing, the output data overwrote other data in the file. To preserve the format of the file, and to avoid writing over the next record, the data had to be the exact same size.

String streams can also be accessed in a bidirectional manner through the `stringstream` class.

> Bidirectional streams have separate pointers for the read position and the write position. When switching between reading and writing, you will need to seek to the appropriate position.

# SUMMARY

Streams provide a flexible and object-oriented way to perform input and output. The most important message in this chapter, even more important than the use of streams, is the concept of a stream. Some operating systems may have their own file access and I/O facilities, but knowledge of how streams and stream-like libraries work is essential to working with any type of modern I/O system.