```
size -= wnodeSize;
status = WDF_WMI_BUFFER_APPEND_STRING(
    WDF_PTR_ADD_OFFSET(wnode, wnode->OffsetInstance),
    size,
    &deviceName,
    &length
);
// Size was precomputed, so this should never fail.
// ASSERT(NT_SUCCESS(status));
```

```
// Write the data, which is the model name as a
// string.
size = wnodeInstanceNameSize;
WDF_WMI_BUFFER_APPEND_STRING(
    WDF_PTR_ADD_OFFSET(wnode, wnode->DataBlockOffset),
    size,
    &modelName,
    &length
);
// Size was precomputed, so this should never fail.
// ASSERT(NT_SUCCESS(status));
```

```
// Indicate the event to WMI. WMI will take care of
// freeing the WMI struct back to pool.
status = IoWMIWriteEvent(wnode);
if(!NT_SUCCESS(status)) {
    KdPrint(("IoWMIwriteEvent failed %x\n", status));
    ExFreePool(wnode);
}
}
```