In that case, the stream needs to remember both a read position and a separate write position. This is also called bidirectional I/O and is covered later in this chapter.

There are two overloads of seekg() and two of seekp(). One overload accepts a single argument, an absolute position, and seeks to this absolute position. The second overload accepts an offset and position, and seeks an offset relative to the given position. Positions are of type std::streampos, while offsets are of type std::streamoff; both are measured in bytes. There are three predefined positions available, as shown in the following table:

| POSITION | DESCRIPTION |
|---|---|
| ios_base::beg | The beginning of the stream |
| ios_base::end | The end of the stream |
| ios_base::cur | The current position in the stream |

For example, to seek to an absolute position in an output stream, you can use the one-parameter overload of seekp(), as in the following case, which uses the constant ios_base::beg to move to the beginning of the stream:

```
outStream.seekp(ios_base::beg);
```

Seeking within an input stream is the same, except that the seekg() member function is used:

```
inStream.seekg(ios_base::beg);
```

The two-argument overloads move to a relative position in the stream. The first argument prescribes how many positions to move, and the second argument provides the starting point. To move relative to the beginning of the file, the constant ios_base::beg is used. To move relative to the end of the file, ios_base::end is used. To move relative to the current position, ios_base::cur is used. For example, the following line moves to the second byte from the beginning of the output stream. Note that integers are implicitly converted to type streampos and streamoff.

```
outStream.seekp(2, ios_base::beg);
```

The next example moves to the third-to-last byte of an input stream:

```
inStream.seekg(-3, ios_base::end);
```

You can also query a stream's current location using the tellg() member function, which returns a streampos that indicates the current position. You can use this result to remember the current marker position before doing a seekg() or to query whether you are in a particular location. There are again separate versions of tellg() for input streams and output streams. Input streams use tellg(), and output streams use tellp().

The following code checks the position of an input stream to determine whether it is at the beginning:

```
streampos curPos { inStream.tellg() };
if (ios_base::beg == curPos) {
    println("We're at the beginning.");
}
```