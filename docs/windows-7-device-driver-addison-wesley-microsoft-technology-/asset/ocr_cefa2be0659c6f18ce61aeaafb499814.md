```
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

First, the driver initializes the **Value** parameter that will receive the requested key value. Next, it opens the registry key by calling **WdfFdoInitOpenRegistryKey**. The **WDF_DEVICEINIT** object provides information that is required to identify the driver-specific key. The next parameter is a **ULONG** that contains flags that identify the key to open; the constant **PLUGPLAY_REGKEY_DEVICE** indicates the device's hardware key. Although the sample requests all access rights to the registry (**STANDARD_RIGHTS_ALL**), the driver only reads the key and does not write to it, so **STANDARD_RIGHTS_READ** would also work. Finally, the driver specifies **WDF_NO_OBJECT_ATTRIBUTES** to indicate that it is not passing an attribute structure for the key object. The output parameter **hKey** receives a handle to the returned **WDFKEY** object.

If the driver successfully opens the hardware key, it can query the key for the requested value. The name of the value is passed into the current function as a pointer to a string. However, the KMDF query method