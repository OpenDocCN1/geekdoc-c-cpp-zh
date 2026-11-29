```
// WdfIoQueueFindRequest takes an extra reference on
// the returned tagRequest to prevent the memory
// being freed. However, the tagRequest is still
// in the queue and can be canceled or removed by
// another thread and completed.
//
```

```
if (prevTagRequest)
{
    WdfObjectDereference (prevTagRequest);
}
```

```
if (status == STATUS_NO_MORE_ENTRIES)
{
    status = STATUS_UNSUCCESSFUL;
    break;
}
```

```
if (status == STATUS_NOT_FOUND)
{
    //
    // The prevTagRequest disappeared from the
    // queue for some reason – either it was
    // canceled or dispatched to the driver. There
    // might be other requests that match our
    // criteria so restart the search.
    //
    prevTagRequest = tagRequest = NULL;
    continue;
}
```

```
if (!NT_SUCCESS (status))
{
    status = STATUS_UNSUCCESSFUL;
    break;
}
```

```
if (FunctionCode ==
    params.Parameters.DeviceIoControl.IoControlCode)
{
    status = WdfIoQueueRetrieveFoundRequest (
        Queue,
        tagRequest, // TagRequest
        Request
    );
}
```