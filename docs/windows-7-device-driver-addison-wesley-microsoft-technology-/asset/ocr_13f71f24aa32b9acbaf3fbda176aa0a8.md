```
FdoData->CSRAddress = NULL;

}
if (FdoData->MappedPorts)
{
MmUnmapIoSpace (FdoData->IoBaseAddress,
FdoData->IoRange);
FdoData->IoBaseAddress = NULL;
}
```