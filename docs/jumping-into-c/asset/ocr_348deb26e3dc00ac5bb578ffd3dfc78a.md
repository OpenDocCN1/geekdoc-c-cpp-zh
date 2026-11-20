```
fstream a_file( "records.bin", ios::trunc | ios::binary | ios::in | ios::out
);
```

```
a_file.write( reinterpret_cast<char*>( & rec.age ), sizeof( rec.age ) );
a_file.write( reinterpret_cast<char*>( & rec.score ), sizeof( rec.score ) );
int len = rec.name.length();
a_file.write( reinterpret_cast<char*>( & len ), sizeof( len ) );
a_file.write( rec.name.c_str(), len + 1 ); // + 1 for the null terminator
```

First, notice the use of the c_str method to get a pointer to the string of characters in memory, as opposed to using the string object itself, which has no guaranteed layout in memory. If your string reads "abc", then calling c_str will give you the address of a sequence of characters with the letters "abc". This string will end with a character having the value 0; this 0 byte is called the null terminator, and it indicates the end of the string.78 A string in this format is called a C string because in C, the C string was the only string format universally available.

It's OK that we are writing character data into the binary file; even though we're writing characters into the file, this is still writing binary data--it just happens to be binary data that is also human-readable.

It's also perfectly fine that we aren't writing out the exact structure we started with--what matters is that we can convert the format of the file on disk into an object in memory, not that we directly write the bytes from memory onto the disk. A file format is a representation of data; a structure is another representation of data. The two are storing the same data, but the format of the structure in memory doesn't need to be the same as the format of the data in the file.

# Reading from a file

To read back from a binary file, we will use the aptly named read method. The read method's arguments are nearly equivalent to the arguments to write: a place to put the data and the amount of data to read.79 To read back an integer from a file, we would write this code:

```
int x = 3;
a_file.read( reinterpret_cast<char*>( & x ), sizeof( x ) );
```

When you work with files, you will need ways to both write and read each kind of data structure you want to store in the file. Let's look at how to read back a PlayerRecord. First, we'll do the easy part, resetting our file position and then reading in the fields age and score that were written directly to disk without changing their format.

```
a_file.seekg( 0, ios::beg );
```

```
PlayerRecord in_rec;
```

```
if ( ! a_file.read( reinterpret_cast<char*>( & in_rec.age ), sizeof(
in_rec.age ) ) )
```

78 Sometimes you will see the null terminator written as '\0'. This is perfectly legitimate way of writing it. The difference between 0 and '\0' is that if you write '\0' then the native variable type is a char, otherwise it is an integer that is converted into a char. For our purposes, either one is fine.

79 One notable difference is that the pointer passed to write may be const, meaning you can pass a pointer to a const object to be written. In this case, by the way, if you're passing in a const object, you need to use reinterpret_cast<const char*>(notice const in the cast).