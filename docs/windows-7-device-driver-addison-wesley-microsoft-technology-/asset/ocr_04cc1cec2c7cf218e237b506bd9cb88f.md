requires the name in a counted Unicode string. Therefore, before querying for the value, the driver calls RtlInitUnicodeString to copy the input string into a string of the correct format.

The driver then queries for the value by calling WdfRegistryQueryUlong, which returns the ULONG value of the key in the Value parameter. The driver then closes the key by calling WdfRegisterClose and the function returns.

The driver's other function to read the registry is similar. The only difference is that PciDrvReadRegistryValue is always called after the WDFDEVICE object has been created and therefore uses a handle to the WDFDEVICE object instead of a handle to the WDFDEVICE_INIT object.

The following is the code for this function:

```
BOOLEAN
PciDrvReadRegistryValue (
    __in PFDO_DATA FdoData,
    __in PWCHAR Name,
    __out PULONG Value
)
{
    WDFKEY hKey = NULL;
    NTSTATUS status;
    BOOLEAN retValue = FALSE;
    UNICODE_STRING valueName;

    PAGED_CODE ();

    *Value = 0;
    status = WdfDeviceOpenRegistryKey (FdoData->WdfDevice,
        PLUGPLAY_REGKEY_DEVICE,
        STANDARD_RIGHTS_ALL,
        WDF_NO_OBJECT_ATTRIBUTES,
        &hKey);

    if (NT_SUCCESS (status)) {
        RtlInitUnicodeString (&valueName, Name);
        status = WdfRegistryQueryULong (hKey,
            &valueName, Value);
        if (NT_SUCCESS (status)) {
            retValue = TRUE;
        }
    }
}
```