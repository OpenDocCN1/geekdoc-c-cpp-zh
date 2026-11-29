The generic API approach used by Zephyr borrows many ideas from Linux such as the character device driver model whose principles are used, in adapted form, in Zephyr.

Figure 3-22 shows the basic nRF Connect SDK/Zephyr SDK device driver architecture.

![](bbox=[0.102, 0.237, 0.896, 0.442])

# Figure 3-22. Zephyr device driver architecture

In Zephyr, there are several device driver types. They all have a similar structure for accessing the properties and methods of a device type instance. The structure consists of a set of pointers: a pointer to the device name string, a pointer to a structure containing configuration details, and a pointer to a structure containing a table of function pointers defining the behavior of the device and a pointer to data. The actual driver code functionality is provided by the functions to which the API function pointers point.

In an application, a device is accessed via a pointer (handle) to a const struct device instance. This pointer is initialized using the macro DEVICE_DT_GET(<node_id>), which takes a devicetree node identifier as an argument. DEVICE_DT_GET() will fail at build time if the device is not allocated by the driver, because, for example, there is no entry for such a device in the devicetree (i.e., it does not exist in the devicetree) or the device status of that device in the devicetree is the disabled status. The failure will be detected at linker time with a linker error of the kind undefined reference to __device_dts_ord<#>.