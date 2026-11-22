```
|| { at the beginning of the system unit. }
```

Reading the source code of this unit can be rather tedious, also because here you can find some of the lower level code of the entire run-time library. So I’ve decided to describe only a very limited selection of its content.

# Selected System Types

As mentioned above, the System unit defines core data types and many types aliases for different numeric types, other ordinal types and strings. There are other core data types (comprising enumerations, records, and strong type aliases) used at the low level by the system, that is worth having a look to:

+   - TVisibilityClasses is an enumeration used for RTTI visibility settings (see Chapter 16 for more details)
+   - TGUID is a record used to represent a GUID on Windows, but also on all other supported operating systems
+   - TMethod is a core record representing the structure used for event handler, with a pointer to a method address and one to a current object (mentioned briefly in Chapter 10)
+   - TMonitor is a record implementing a thread synchronization mechanism (called “monitor”) invented by C.A.R Hoare and Per Brinch Hansen and detailed on wikiPedia under the voice “Monitor synchronization”. This is a core threading support feature of the language itself, as the TMonitor information is attached to any object in the system.
+   - TDateTime is a strongly typed alias of the Double type, used to store date information (in the integral part of the value) and time information (in the decimal part). Further aliases include the types TDate and TTime. These types are covered in Chapter 2.
+   - THandle is an alias of numeric types, used to represent a reference to an operating system object, generally called a “handle” (as least in the Windows API jargon).
+   - TMemoryManagerEx is a record holding the core memory operations that allows replacing the system memory manager with a custom one (this is the newer version of TMemoryManager) still available for backwards compatibility.
+   - THeapStatus is a record with information about the status of the heap memory, shortly mentioned in Chapter 13.