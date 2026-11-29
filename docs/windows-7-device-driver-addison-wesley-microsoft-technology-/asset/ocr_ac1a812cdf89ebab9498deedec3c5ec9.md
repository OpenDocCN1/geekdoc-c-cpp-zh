A driver that supplies WMI data to a class or port driver must support the driver-type-specific WMI interfaces that are defined by the class or port driver. For example, a SCSI minport driver must set **WmiData Provider** to TRUE in the **PORT_CONFIGURATION_INFORMATION** structure and handle **SRB_FUNCTION_WMI** requests from the SCSI port driver.

Similarly, a connection-oriented NDIS minport driver that defines custom data blocks must support **OID_GEN_CO_SUPPORTED_GUIDS**; otherwise, NDIS maps those OIDs and status indications returned from **OID_GEN_SUPPORTED_LIST** that are common and known to NDIS to GUIDs defined by NDIS.

# 11.5 WMI Class Names and Base Classes

WMI class names are case-insensitive, must start with a letter, and cannot begin or end with an underscore. All remaining characters must be letters, digits, or underscores.

WMI client applications can access a driver's WMI class names and display them to users. Descriptive class names can help make classes more intuitive to use.

WMI class names must be unique within the WMI name space. Consequently, a driver's WMI class names cannot duplicate those defined by another driver.

To help prevent name collisions, a driver writer can define a driver-specific base class and define all of the driver's WMI classes from that base class. The class name and base class name together are more likely to yield a unique name. For example, the following shows an abstract base class for a serial driver's data blocks:

```
// Serial drivers' base class for data blocks
[abstract]
class MSSerial {
}

// Example class definition for a data block
[
    // Class qualifiers
]
class MSSerial_StandardSerialInformation : MSSerial
{
    // Data items
}
```