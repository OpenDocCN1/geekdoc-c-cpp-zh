# # The basic syntax for creating a BinaryReader object

```
new BinaryReader(stream)
```

# ## Common methods of the BinaryReader class

| Method | Description |
| :--- | :--- |
| PeekChar() | Returns the next available character in the input stream without advancing to the next position. If no more characters are available, this method returns -1. |
| Read() | Returns the next available character from the input stream and advances to the next position in the file. |
| ReadBoolean() | Returns a Boolean value from the input stream and advances the current position of the stream by one byte. |
| ReadByte() | Returns a byte from the input stream and advances the current position of the stream accordingly. |
| ReadChar() | Returns a character from the input stream and advances the current position of the stream accordingly. |
| ReadDecimal() | Returns a decimal value from the input stream and advances the current position of the stream by 16 bytes. |
| ReadInt32() | Returns a 4-byte signed integer from the input stream and advances the current position of the stream by 4 bytes. |
| ReadString() | Returns a string from the input stream and advances the current position of the stream by the number of characters in the string. |
| Close() | Closes the BinaryReader object and the associated FileStream object. |

# ## Code that reads data from a binary file into a collection of Product objects

```
BinaryReader binaryIn =
   new BinaryReader(
   new FileStream(path, FileMode.OpenOrCreate, FileAccess.Read));

List<Product> products = new List<Product>();
while (binaryIn.PeekChar() != -1)
{
   Product product = new Product();
   product.Code = binaryIn.ReadString();
   product.Description = binaryIn.ReadString();
   product.Price = binaryIn.ReadDecimal();
   products.Add(product);
}

binaryIn.Close();
```

# ## Description

+   - You use a BinaryReader object to read a single character or an entire field from a binary file. To read a single character, you use the Read method. And to read a field, you use the method that indicates the type of data the field contains.
+   - You can use the PeekChar method to determine if the input stream is positioned at the end of the stream.