```
Write the three fields to the file.
bwrtFile.Write(textInput.Font.Name);
bwrtFile.Write(textInput.Font.Size);
bwrtFile.Write(unchecked((int)textInput.Font.Style));
bwrtFile.Close();
```

Reader and writer objects wrap themselves around a Stream object and can provide their functionality only through their contained Stream object. In Listing 5.1, to write the same structure to a socket instead of to a file, you would create a NetworkStream object instead of a FileStream object. All other code would remain the same.

# 5.2.4 Encoding and Decoding Data

As data is being transferred, it can also be encoded or decoded. Encoding converts data from Unicode to another character set. Among supported character set conversions, applied as the bytes are being transferred between the storage media and the stream, are 7-bit ASCII, 8-bit Unicode (UTF-8), Simplified Chinese, and Japanese shift-jis. Decoding converts characters from these character sets into Unicode.

Encoding is done by members of the System.Text.Encoding class. Pick the encoding you want and specify it as a constructor parameter of the reader or writer object. The encoding properties of reader and writer objects cannot be changed after the object has been created. Table 5.4 shows the common properties and methods of the Encoding class, and Table 5.5 shows several of the more common encodings.

TABLE 5.4: The EncodingClass Properties and Methods

| Properties and Methods | Description |
| :--- | :--- |
| Convert | Converts a byte array from one encoding to another |
| GetEncoding | Gets the object that does the encoding for a specified code page or encoding name; e.g., GetEncoding(1252) or GetEncoding("6818038*") (see Table 5.5) |
| Default | Gets the object that does default (UTF-7) encoding |
| ASCII | Gets the object that does ASCII II encoding |
| Unicode | Gets the object that does Unicode encoding |
| BigEndianUnicode | Gets the object that does big-endian encoding + |