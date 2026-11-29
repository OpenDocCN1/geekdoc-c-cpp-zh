
__in IWDFDriver *FxDriver,
__in IWDFDeviceInitialize *FxDeviceInit
)
/**

### Routine Description:

This method initializes the device callback object and creates the partner device object.

The method should perform any device specific configuration that could fail (these can't be done in the constructor) must be done before the partner object is created), or can be done after the partner object is created and isn't influenced by any device level parameters that the parent (the driver in this case) might set.

### Arguments:

FxDeviceInit - the settings for this device.

### Return Value:

status.

```
--*/
{
IWDFDevice *fxDevice;
HRESULT hr;
// Configure things like the locking model before we
// create our partner device.
//
// TODO: Set the locking mode. The skeleton uses device level
// locking, but you can choose "none" as well.
//
FxDeviceInit->SetLockingConstraint (WdfDeviceLevel);
//
// TODO: If you're writing a filter driver indicate that
// here.
//
```

// FxDeviceInit->SetFilter();
//
//
// TODO: Any per-device initialization which must be done
//     before creating the partner object.
// //
// // Create a new FX device object and assign the new
// // callback object to handle any device level events that
// // occur.
// //
//
// QueryIUnknown references the IUnknown interface that it
// // returns (which is the same as referencing the device). We
// // pass that to CreateDevice, which takes its own reference
// // if everything works.
// //
//
{
    IUnknown *unknown = this->QueryIUnknown();

    hr = FxDriver->CreateDevice(FxDeviceInit, unknown,
                                &FxDevice);

    unknown->Release();
}

// If that succeeded, then set our FxDevice member variable.
// //

if (S_OK == hr)
{
    m_FxDevice = fxDevice;

    // Drop the reference we got from CreateDevice. Since
    // // this object is partnered with the framework object
    // // they have the same lifespan. There is no need for an
    // // additional reference.
    // //

}

return hr;
}
```

The **Initialize** method first sets the locking model for the driver by calling the **SetLockingConstraint** method of the **IWdfDeviceInitialize** interface. The locking model determines whether the framework calls the driver's callback methods concurrently on a per-device-object level or not at all. The **Skeleton** driver sets **WdfDeviceLevel**, which means that the framework synchronizes calls to methods at the device object level or lower. Therefore, the driver does not require code to synchronize access to shared data in such methods.

Device-level applies to methods on the **IWdfIoQueue** interface, the **IFileCallbackCleanup** interface, and the **IFileCallbackClose** interface. The **IWdfIoQueue** interface is implemented by the I/O queue object, and the **IFileCallbackCleanup** and **IFileCallbackClose** interfaces are implemented by the device object.

The **Skeleton** does not support physical hardware, so it does not set any Plug and Play characteristics. If it supported an actual Plug and Play device, it might also have to specify whether the device is ejectable, lockable, and other similar settings.

After the driver has set the device characteristics, it can call UMDSF to create the framework's device object. The **IWdfDriver::CreateDevice** method takes a pointer to the **IWdfDeviceInitialize** object that was passed to the driver, a pointer to the driver's callback object, and a location in which to return the handle to the created framework device object. To get a pointer to the device callback object, the driver calls **QueryUnknown** on the current interface. It then passes this pointer when it calls **CreateDevice**. Calling **QueryUnknown** adds a reference on the **IUnknown** interface it returns—in this case, the driver's callback object interface. After the **CreateDevice** method returns, the driver releases this reference.

If UMDSF successfully creates the framework device object, the driver initializes the variable **m_FxDevice** to hold the pointer to the returned interface. It then calls the **Release** method to release the reference that the **CreateDevice** method added on the returned interface. The **m_FxDevice** interface has the same lifetime as the framework's **IWdfDevice** interface, so this reference is not required to ensure that the interface persists for the driver.

## 4.7.4.3 Configure Method

The **Configure** method handles tasks that are related to configuration after the framework and device callback objects have been created. The Skeleton driver's OnDeviceAdd callback invokes the Configure method after CreateInstance has successfully returned.

In the Skeleton driver, Configure is a stub. In a driver that handles I/O requests, this method would create and configure I/O queues and queue callback objects.

## 4.7.4.4 QueryInterface Method

The QueryInterface method returns a pointer to any of the device callback object's interfaces. It takes the interfaceId as an input parameter and returns a pointer to the interface.

The Skeleton driver does not implement any of the event callback interfaces for the device object because it does not support actual hardware. Therefore, it simply returns the pointer to the IUnknown interface of the base class CUnknown, as follows:

```
return CUnknown::QueryInterface(InterfaceId, object);
```

In a driver that supports actual hardware, this method should validate the input interfaceId and return a pointer to the requested interface.

## 4.8 Using the Skeleton Driver as a Basis for Development

The Skeleton driver is designed for use as a basis for UMDF driver development. By customizing the existing code and adding some of your own code, you can create a driver for your specific device. The following tasks are required:

- Customize the exports.
- Customize the Sources file.
- Customize the INF file.
- Customize the Comsup.cpp file.
- Add device-specific code to the Driver.cpp file.
- Add device-specific code to the Device.cpp file.

For most drivers, you can use the following files from the Skeleton unchanged:

- Resource.h
- Makefile
- ComSup.cpp and ComSup.h, which supply basic support for COM
- DllSup.cpp, which supports basic DLL functions

### 4.8.1 Customize the Exports File

The file Exports.def lists the library and function names that the DLL exports. To customize this file, replace the value in the LIBRARY statement with the name of the binary file that contains the DLL. For example:

```
LIBRARY "MyDevice.DLL"
```

Your driver must export the DLLGetClassObject function, so you can leave the EXPORTS area unchanged.

### 4.8.2 Customize the Sources File

The Sources file defines environment variables and settings that are required to build the driver. It is input to the generic makefile that is supplied with the samples. To create a makefile to build your own driver, you do not edit the generic makefile. Instead, you edit the Sources file.

To customize the Sources file:

- Change the **TARGETNAME** statement to include the name for your driver. For example:

```
TARGETNAME=MyDevice
```

- Change the **SOURCES** statement to include the source files for your driver. For example:

```
SOURCES=\\
MyDevice.rc \\
dllsup.cpp \\
comsup.cpp \\
driver.cpp \\
device.cpp \\
```

- Change the **NTTARGETFILES** statement to include the INF files and any other miscellaneous files for your driver. For example:

```
NTTARGETFILES=$(OBJ_PATH)\$(O)\UMDFskeleton_Root.inf\\$(OBJ_PATH)\$(O)\UMDFskeleton_OSR.inf
```

### 4.8.3 Customize the INX File

The INX file contains the INF that is used to install the driver. To use this file as a basis for your own driver's installation, you must change a variety of settings. The following list outlines the types of required changes:

- Change the [Manufacturer] section to include the name of your company and the [Manufacturer.NT$ARCH$] section to include the name and location of your driver.
- Change the [SourceDisksFiles] section to include the name of your DLL.
- If your driver is a filter driver, change the [DDInstall.Services] section to install the reflector as the top filter driver in the kernel mode device stack. If your driver is a function driver, the [DDInstall.Services] section should install the reflector as the service for the device.
- Change the [DDInstall.Wdf] section to install your driver as a service and list it in the UMDFServiceOrder directive.
- If your driver performs impersonation, add the UMDF-Impersonation directive that specifies the maximum impersonation level for the driver.
- In the [UMDFServiceInstall] section, change the name of the binary to the name of your driver binary and specify your driver's class ID in the DriverCLSID directive.
- In the UMDeviceCopy section, specify the name of your DLL.
- In the [Strings] section, change the strings to specify the name of your company, installation medium, and so forth.

Additional changes might be required depending on the type of device that your driver supports or whether yours is a software-only driver.

### 4.8.4 Customize the Comsup.cpp File

If you change the name of the driver class to something different from CMyDriver, you must change the following line in CClassFactory::CreateInstance to reflect the new class name:

```
hr = CMyDriver::CreateInstance(&driver);
```
