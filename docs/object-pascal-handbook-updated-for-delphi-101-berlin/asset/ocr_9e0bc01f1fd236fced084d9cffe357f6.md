In this section I'm focusing on the techniques you can use to track memory usage, monitor anomalous situations, and find memory leaks. This is important knowledge for a developer, even if it isn't really part of the language per se, but more of the run-time support. Also, the implementation of the memory manager depends on the target platform and operating system, and you can even plug-in a custom memory manager in an Object Pascal application (not that this is a common though).

Notice that all of the discussion related with tracking memory status, memory managers, leak detection relate only to heap memory. The stack and the global memory are managed differently and you basically have no power to intervene, but these are also memory areas that rarely cause any trouble.

# Memory Status

What about tracking heap memory status? The RTL offers a couple of handy functions, GetMemoryManagerState and GetMemoryMap. While the memory manager state is an indication of the number of allocated blocks of various sizes, the heap map is quite nice as it depicts the memory status of the application at the system level. You can examine the actual status of each following memory block by writing code like:

```
for I := Low(AMemoryMap) to High(AMemoryMap) do
begin
  case AMemoryMap[I] of
    csUnallocated: ....
    csAllocated: ....
    csReserved: ....
    cssSysAllocated: ....
    cssSysReserved: ....
  end;
end;
```

# FastMM4

On the Windows platform, the current Object Pascal memory managed is called FastMM4 and was developed as an open source project mainly by Pierre La Riche, a Delphi programmer from South Africa. FastMM4 optimizes the allocation of memory, speeding it up and freeing more RAM for subsequent use. FastMM4 is capable of doing extensive memory checks on effective memory clean-up, on incorrect use of deleted objects, including interface based access to that data, on memory overwrites and on buffer overruns. It can also provide some feedback on left-over objects, helping you track memory leaks.