For each object, the figure shows which other object(s) must be in its parent chain. These objects are not necessarily the immediate parent but could be the grandparent, great-grandparent, and so forth. For example, Figure 6.1 shows the WDFDEVICE object as parent of the WDFQUEUE object. However, a WDFQUEUE object could be the child of a WDFIOTARGET object, which in turn is the child of a WDFDEVICE object. Thus, the WDFDEVICE object is in the parent chain for the WDFQUEUE object. The object hierarchy affects the object's lifetime. The parent holds a reference count for each child object. When the parent object is deleted, the child objects are deleted and their callbacks are invoked in a defined order. Table 6.4 lists all the KMDF object types.

**Table 6.4 KMDF Object Types**

| Object | Type | Description |
| :--- | :--- | :--- |
| Child list | WDFCHILDLIST | Represents a list of the child devices for a device. |
| Collection | WDFOLLECTION | Describes a list of similar objects, such as resources or the devices for which a filter driver filters requests. |
| Device | WDFDEVICE | Represents an instance of a device. A driver typically has one WDFDEVICE object for each device that it controls. |
| DMA common buffer | WDFCOMMON BUFFER | Represents a buffer that can be accessed by both the device and the driver to perform DMA. |
| DMA enabler | WDFDMAENABLER | Enables a driver to use DMA. A driver that handles device I/O operations has one WDFDMAENABLER object for each DMA channel within the device. |
| DMA transaction | WDFDMATRANSACTION | Represents a single DMA transaction. |
| Deferred Procedure Call (DPC) | WDFDPC | Represents a Deferred Procedure Call. |
| Driver | WDFDRIVER | Represents the driver itself and maintains information about the driver, such as its entry points. Every driver has one WDFDRIVER object. |