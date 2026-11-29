If this step succeeds, the most likely problem is that the members of WMIIREGINFO, such as MofResourceName, are specified incorrectly. Alternatively, the problem could be that your MOF file specifies a class derived from a base class that doesn't exist.

+   7. If the driver is using dynamic MOF data, check that the driver is receiving WMI IRP requests for the MSWmi_MofData-GUID GUID and that is completing the IRP successfully and with no error logged.

# 11.7.2 Driver's WMI Properties or Methods Cannot Be Accessed

Use the following steps if you cannot access the driver's WMI properties or methods:

+   1. Use `wmifocf driver.bmf` to check if the binary MOF file format is correct.
+   2. Check the system event log for errors.
+   3. Check the WMI WDM Provider log for errors.
+   4. Make sure the driver receives a WMI IRP whenever you use Wbemtest to query the driver's classes. If not, check that the specified GUID in the MOF file matches the GUID the driver is expecting. Also check that the driver is receiving the WMI registration request, it is succeeding, and the driver is registering the right GUIDs.
+   5. If the driver receives the IRP, ensure that the IRP is completed successfully, and that the driver is returning the right type of `WNOF_XXX` structure.
+   6. If Wbemtest returns an error, click the More Information button and check the Description property for a description of the error.
+   7. For methods, check that your driver supports handling the IRP_MN_QUERY_ALL_DATA and IRP_MN_QUERY_SINGLE_INSTANCE requests for the method's GUID. WMI always performs one of those two requests before executing a method.