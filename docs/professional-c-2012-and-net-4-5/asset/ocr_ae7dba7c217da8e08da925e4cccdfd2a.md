```
nBytesRead = nextLine.Length;
if (nBytesRead > MaxBytes)
    break;
result.Add(nextLine);
}
sr.Close();
}
return result;
}
```

That completes the code for this sample.

If you run ReadWriteText, read in the Default.aspx file, and then save it, the file will be in Unicode format. You would not be able to discern this from any of the usual Windows applications. Notepad, WordPad, and even the ReadWriteText example will still read the file in and display it correctly under most versions of Windows, but because Windows 9x doesn't support Unicode, applications like Notepad won't be able to understand the Unicode file on those platforms. (If you download the example from the Wrox Press website at www.wrox.com, you can try this.) However, if you try to display the file again using the earlier BinaryReaderFile sample, you can see the difference immediately, as shown in Figure 24-12. The two initial bytes that indicate the file is in Unicode format are visible, and thereafter every character is represented by 2 bytes. This last fact is obvious because the high-order byte of every character in this particular file is zero, so every second byte in this file now displays x00.

# MAPPED MEMORY FILES

If you have been working your entire coding life with only managed code, then mapped-memory files might be a brand-new concept. .NET Framework 4.5 supplies mapped-memory files as part of your toolkit for building applications with the System.IO.MemoryMappedFiles namespace.

![](bbox=[0.51, 0.43, 0.88, 0.75])

FIGURE 24-12

It is always possible to use the concept of mapped-memory files by doing some P/Invokes to the underlying Windows APIs, but with of the System.IO.MemoryMappedFiles namespace, you can work with managed code rather than operate in the cumbersome P/Invoke world.

Mapped-memory files and the use of this namespace is ideal when your application requires frequent or random access to files. Using this approach enables you to load part or all of the file into a segment of virtual memory, which then appears to your application as if this file is contained within the primary memory for the application.

Interestingly, you can use this file in memory as a shared resource among more than one process. Prior to this, you might have been using Windows Communication Foundation (WCF) or Named Pipes to communicate a shared resource between multiple processes, but now you can share a mapped-memory file between processes using a shared name.

To work with mapped-memory files, you have to work with a couple of objects. The first is a mapped-memory file instance that loads the file. The second is an accessor object. The following code writes to the mapped-memory file object and then reads from it. The write is also happening when the object is disposed: