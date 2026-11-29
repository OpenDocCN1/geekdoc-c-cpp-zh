
```c
WdfObjectDereference (tagRequest);

if (status == STATUS_NOT_FOUND)
{
    // The TagRequest disappeared
    // for some reason - either it was
    // canceled or dispatched to the driver.
    // Other requests might match our
    // criteria so restart the search.
    prevTagRequest = tagRequest = NULL;
    continue;
}

if (!NT_SUCCESS (status))
{
    status = STATUS_UNSUCCESSFUL;
    break;
}

// Found a request. Drop the extra reference
// before returning.
ASSERT (*Request == tagRequest);
status = STATUS_SUCCESS;
break;
}
else
{
    // This is not the request we need. Drop the
    // reference on the tagRequest after looking for
    // the next request.
    prevTagRequest = tagRequest;
    continue;
}
} while (TRUE);

return status;
}
```

The sample driver starts by calling **WDF_REQUEST_PARAMETERS_INIT** to initialize a **WDF_REQUEST_PARAMETERS** structure. Later, when the driver calls **WdfIoQueueFindRequest**, KMDF returns the parameters for the request in this structure.

Next, the driver initializes the variables that it uses to keep track of the requests it has saved through. The variable **prevTagRequest** holds a handle to the previous request that the driver inspected, and **tagRequest** holds a handle to the current request. The driver initializes both values to **NULL** before it starts searching.

The search is conducted in a loop. Each time **NICGetIoctlRequest** calls **WdfIoQueueFindRequest**, it passes **prevTagRequest** to indicate where KMDF should start searching and passes a pointer to **tagRequest** to receive the handle to the current request. **WdfIoQueueFindRequest** also takes a handle to the queue, a handle to the related file object, and a pointer to the initialized **WDF_REQUEST_PARAMETERS** structure. The **PCIDRV** sample does not use file objects, so it passes **NULL** for the object handle. Note that the driver reinitializes the **WDF_REQUEST_PARAMETERS** structure before each call, thus ensuring that it does not receive old data.

On the first iteration of the loop, **prevTagRequest** is **NULL**. Therefore, the search starts at the beginning of the queue. **WdfIoQueueFindRequest** searches the queue and returns the request’s parameters (in the **Params** variable) and a handle to the request (in **tagRequest**). To prevent another component from deleting the request while the driver inspects it, **WdfIoQueueFindRequest** takes out a reference on request.

**NICGetIoctlRequest** compares the function code value that was returned in the request’s parameters structure with the function code that the caller passed in. If the codes match, the driver calls **WdfIoQueueRetrieveFoundRequest** to dequeue the request. **WdfIoQueueRetrieveFoundRequest** takes three parameters: the handle to the queue, the handle returned by **WdfIoQueueFindRequest** that indicates which request to dequeue, and pointer to a location that will receive a handle to the dequeued request.

When **WdfIoQueueRetrieveFoundRequest** returns successfully, the driver “owns” the retrieved request. It deletes extra reference previously taken on the request by calling **WdfObjectDereference**. It then exits from the loop, and the **NICGetIoctlRequest** function returns a handle to the retrieved request. The caller can then perform the I/O operations that are required to satisfy the requester.

If the function codes do not match, the driver sets **prevTagRequest** to **tagRequest** so that the search starts at the current location in the queue. However, the driver does not yet dereference the request object that **prevTagRequest** represents. It must maintain this reference until **WdfIoQueueFindRequest** has returned on the next iteration of the loop. The loop then executes again. This time, if **WdfIoQueueFindRequest** successfully finds a request, the driver deletes the reference that **WdfIoQueueFindRequest** acquired for the **prevTagRequest** and then compares the function codes as it did in the previous iteration.

If the request is no longer in the queue, **WdfIoQueueFindRequest** returns STATUS_NOT_FOUND. For example, the request might not be in the queue if it was canceled or was already retrieved by another thread. **WdfIoQueueRetrieveFoundRequest** can also return this same status if the handle passed in **tagRequest** is not valid. If either of these errors occurs, the driver restarts the search at the beginning. If either of these methods fails for any other reason, such as exhausting the queue, the driver exits from the loop.

## 13.6 Reading and Writing the Registry

KMDF includes numerous methods with which a driver can read and write the registry. These methods enable the driver to create, open, and close a registry key, and to query, change, and delete the values of keys and individual data items within them.

To read the value of a registry key, a driver opens the registry key and then calls a method that queries the registry for data. A driver can read the registry either before or after creating its device object.

To read the registry before creating the device object, a driver calls the **WdfFdoInitOpenRegistryKey** method with the following parameters:

- A handle to the **WDFDEVICE_INIT** structure that was passed to its **EvtDriverDeviceAdd** function.
- A **ULONG** value that identifies the key to open.
- A bit mask that indicates the type of required access.
- An optional attribute structure.
- A location to receive a handle to a **WDFKEY** object.

The **WDFDEVICE_INIT** structure contains settings that the framework requires before the device object has been created. **WdfFdoInitOpenRegistryKey** requires some of this information so that it can find the requested key.

To read the registry after creating the device object, a driver calls **WdfDeviceOpenRegistryKey** with a handle to the device object instead of the **WDFDEVICE_INIT** structure.

To get the value of a single setting within the key, the driver must query the key. KMDF provides several query methods, each of which returns a different type of value. For example, if the information is stored as a ULONG, the driver calls **WdfRegistryQueryULong** with the handle to the keys, a pointer to the name of the value, and a pointer to a ULONG variable to receive the value. After completing its query, the driver closes the registry key by calling **WdfRegistryClose**.

### 13.6.1 Code to Read and Write the Registry

The PCIDRV sample provides functions that

- Read a REG_DWORD registry value that was written by another user mode or kernel mode component.
- Read a REG_DWORD registry value that was stored under the device key.
- Write a REG_DWORD registry value that was stored under the device key.

These functions are in the **pcidrv.c** source file.

The PCIDRV sample driver's **PciDrvReadFdoRegistryKeyValue** function is called from the **EvtDriverDeviceAdd** callback, before the driver creates the device object. It reads a key that the driver's INF wrote at installation, which indicates whether the driver was installed as an **NDIS** upper-edge miniport driver. This information is important because it determines whether the driver registers certain power policy and I/O event callbacks. If the driver was installed as an upper-edge miniport driver, it is not the power policy manager for its device; **NDIS** manages power policy.

The following is the source code for this function:

```c
BOOLEAN
PciDrvReadFdoRegistryKeyValue (
    __in PWDFDEVICE_INIT DeviceInit,
    __in PWCHAR Name,
    __out PULONG Value
    )
{
    WDFKEY hKey = NULL;
    NTSTATUS    status;
    BOOLEAN     retValue = FALSE;
    UNICODE_STRING valueName;

    PAGED_CODE();

    *Value = 0;
    status = WdfFdoInitOpenRegistryKey (DeviceInit,
                                         PLUGPLAY_REGKEY_DEVICE,
                                         STANDARD_RIGHTS_ALL,
                                         WDF_NO_OBJECT_ATTRIBUTES,
                                         &hKey
                                         );

    if (NT_SUCCESS (status))
    {
        RtlInitUnicodeString (&valueName, Name);
        status = WdfRegistryQueryULong (hKey,
                                         &valueName,
                                         Value
                                         );

        if (NT_SUCCESS (status))
        {
            retValue = TRUE;
        }

        WdfRegistryClose (hKey);
    }

    return retValue;
}
```

First, the driver initializes the **Value** parameter that will receive the requested key value. Next, it opens the registry key by calling **WdfFdoInitOpenRegistryKey**. The **WDFDEVICE_INIT** object provides information that is required to identify the driver-specific key. The next parameter is a **ULONG** that contains flags that identify the key to open; the constant **PLUGPLAY_REGKEY_DEVICE** indicates the device's hardware key. Although the sample requests all access rights to the registry (**STANDARD_RIGHTS_ALL**), the driver only reads the key and does not write to it, so **STANDARD_RIGHTS_READ** would also work. Finally, the driver specifies **WDF_NO_OBJECT_ATTRIBUTES** to indicate that it is not passing an attribute structure for the key object. The output parameter **hKey** receives a handle to the returned **WDFKEY** object.

If the driver successfully opens the hardware key, it can query the key for the requested value. The name of the value is passed into the current function as a pointer to a string. However, the KMDF query method
