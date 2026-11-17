# 3. **Memory-Mapped Files:** Memory-mapped files provide a way to map a file into memory, allowing direct access to file data without traditional read/write operations, which can improve I/O performance for large files.

```
```csharp
public void ReadMemoryMappedFile(string filePath)
{
    using (var mmf = MemoryMappedFile.CreateFromFile(filePath, FileMode.Open))
    using (var stream = mmf.CreateViewStream())
    {
        byte[] buffer = new byte[4096];
        int bytesRead;
        while ((bytesRead = stream.Read(buffer, 0, buffer.Length)) > 0)
        {
            // Process read data
```
```