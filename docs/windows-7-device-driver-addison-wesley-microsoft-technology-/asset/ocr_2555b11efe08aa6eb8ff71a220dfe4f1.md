# Table 9.3 KMDF Feature Support in Samples (continued)

| KMDF Feature | Sample |
| :--- | :--- |
| Preprocessing callbacks for IRP_MJ_FLUSH_BUFFERS, IRP_MJ_QUERY_INFORMATION, and IRP_MJ_SET_INFORMATION | Serial |
| Raw PDO | Kbfiltr, OsrUsbFx2 |
| Registry | Fakemodem, PCIDRV, Ramdisk, Serial, Toaster bus |
| Self-managed I/O | Echo, PCIDRV |
| Symbolic links to device names | Fakemodem, Ramdisk |
| Synchronization scope | Echo |
| Timer objects | Echo |
| USB device support | OsrUsbFx2 |
| Wake signal support | OsrUsbFx2, PCIDRV, Serial |
| Windows management instrumentation (WMI) | Firefly, PCIDRV, Serial, Toaster function |
| Work items | AMCC5933, PCIDRV |

# 9.1 Differences between KMDF and WDM Samples

The KMDF samples are based on the similarly named Windows Driver Model (WDM) samples that are provided in the Windows Driver Kit (WDK). With a few exceptions, the corresponding drivers support similar features. If you are experienced with WDM, you might find useful a comparison of the KMDF and WDM samples.

The primary difference between the samples is that the KMDF samples are much shorter and less complex. The reason is that KMDF implements most of the details of WMD, so that you can avoid writing many lines of code that perform common tasks and implement common features required in all drivers. Instead, you define callbacks for the conditions and events that your driver must handle.

For example, KMDF driver, like WDM drivers, support Plug and Play and power management for their devices. WDM drivers typically include thousands of lines of code to ensure that they handle every possible state