# 5.2.3 Higher-Level I/O

The .NET Compact Framework supports some of the higher-level I/O .NET classes. Various reader and writer classes, summarized in Table 5.3, deliver a higher level of abstraction by providing data-specific functionality for any stream regardless of its actual storage media. They do this by wrapping themselves around one of the Stream objects that were listed in Table 5.2.

# TABLE 5.3: Data-Specific I/O Classes (Higher-Level Readers/Writers)

| Interface (Abstract Base) Class | Implementation Class | Description | Key Methods |
| :--- | :--- | :--- | :--- |
| TextReader | N/A | Abstract base class; defines the interface for reading bytes as characters, strings, or lines | Read<br>ReadLine<br>ReadBlock<br>ReadToEnd<br>Close |
| TextReader | StreamReader<br>StringReader | Reads characters and strings from a stream (StreamReader) or from a string (StringReader) | See above |
| TextWriter | N/A | Abstract base class; defines the interface for writing bytes as characters, strings, or lines | Close<br>Flush<br>Write<br>WriteLine |
| TextWriter | StreamWriter<br>StringWriter | Writes characters and strings to a stream (StreamWriter) or to a string (StringWriter) | See above |
| N/A | BinaryReader | Reads value data types from a stream | Close<br>Read<br>ReadBoolean<br>ReadByte<br>ReadChar |