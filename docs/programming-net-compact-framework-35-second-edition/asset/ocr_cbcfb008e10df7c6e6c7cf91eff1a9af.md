```
{
// Copy the characters to the native buffer.
Marshal.Copy(achCaption, 0, ipCaption, cch);
MessageBox(IntPtr.Zero, strText, ipCaption, 0);
Marshal.FreeHGlobal(ipCaption);
}
```

The code shows the four steps you always follow when using IntPtr and Marshal to send parameter data to a native function.

+   1. Allocate the memory. The memory allocation is performed by calling the Marshal.AllocHGlobal function, a member of the Marshal class.
+   2. Copy data to that memory. We copy the data to that memory by calling the Marshal.Copy method.
+   3. Pass the pointer as a function parameter, which in our example is the third parameter to the MessageBox function. Notice that we need a different P/Invoke declaration for the MessageBox function than we encountered before: one with an IntPtr as the third parameter.
+   4. Free the memory, by calling the Marshal.FreeHGlobal function.

We might need another step if the called function wrote any values to the buffer. The additional step—after step 3 and before step 4—would be to copy those values from the buffer to managed memory.

We do not need to do this to pass a string to a native function, of course.

But this same approach works on any kind of array to handle manual parameter marshaling. A string, after all, is just an array of characters. In Windows CE, of course, that means an array of 2-byte Unicode characters.

# Marshaling of the String Class

In the desktop .NET Framework, strings are marshaled automatically using a technique similar to the one shown here—memory is allocated and the string is copied to that memory. By contrast, automatic string marshaling in the .NET Compact Framework involves no extra memory and no copying, so it is faster and uses less memory. In the .NET Compact Framework, native functions get a pointer to the managed string's internal memory.