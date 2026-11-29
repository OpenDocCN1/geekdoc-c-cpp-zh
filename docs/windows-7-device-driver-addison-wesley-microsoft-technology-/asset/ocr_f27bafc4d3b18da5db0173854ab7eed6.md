| Object | Type | Description |
|---|---|---|
| Synchronization: wait lock | WDFWAITLOCK | Represents a wait lock, which synchronizes access to data at PASSIVE_LEVEL. |
| Timer | WDFTIMER | Represents a timer that fires either once or periodically and causes a callback routine run. |
| USB device | WDFUSBDEVICE | Represents a USB device. |
| USB interface | WDFUSBINTERFACE | Represents an interface on a USB device. |
| USB pipe | WDFUSBPIPE | Represents a pipe in a USB interface. |
| Windows Management Instrumentation (WMI) instance | WDFWMIINSTANCE | Represents an individual WMI data block that is associated with a particular provider |
| WMI provider | WDFWMIPROVIDER | Represents the schema for WMI data blocks that the driver provides. |
| Work item | WDFWORKITEM | Represents a work item, which runs in a system thread at PASSIVE_LEVEL. |

# 6.6.3 Object Attributes

Every KMDF object is associated with a set of attributes. The attributes define information that KMDF requires for objects, as listed in Table 6.5.

| Field | Description |
|---|---|
| ContextSizeOverride | Size of the context area; overrides the value in **ContextTypeInfo>ContextSize.** |
| ContextTypeInfo | Pointer to the type information for the object context area. |
| EvtCleanupCallback | Pointer to a callback routine that is invoked to clean up the object before it is deleted; the object might still have references. |