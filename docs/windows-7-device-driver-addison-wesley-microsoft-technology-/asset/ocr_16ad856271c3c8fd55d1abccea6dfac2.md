```
```c
ULONG wnodeDataBlockSize;
ULONG wnodeInstanceNameSize;
ULONG size;
ULONG length;
UNICODE_STRING deviceName;
UNICODE_STRING modelName;
NTSTATUS status;
```
```

```
```
// *NOTE*
// WdfWmiFireEvent only fires single instance events at
// the present, so continue to use this method of firing
// events
// *NOTE*
```
```

```
```c
RtlInitUnicodeString(&modelName, L"Sonali\\0\\0");
```
```

```
```
// Get the device name.
//
```
```

```
```c
status = GetDeviceFriendlyName(&Device, &memory);
if(INT_SUCCESS(status)) {
    return status;
}
```
```

```
```c
RtlInitUnicodeString(&deviceName, (PWSTR)
WdfMemoryGetBuffer(memory, NULL));
```
```

```
```
// Determine the amount of wnode information we need.
//
```
```

```
```c
wnodeSize = sizeof(WNODE_SINGLE_INSTANCE);
wnodeInstanceNameSize = deviceName.Length + sizeof(USHORT);
wnodeDataBlockSize = modelName.Length + sizeof(USHORT);
size = wnodeSize + wnodeInstanceNameSize +
       wnodeDataBlockSize;
```
```

```
```
// Allocate memory for the WNODE from NonPagedPool
//
```
```