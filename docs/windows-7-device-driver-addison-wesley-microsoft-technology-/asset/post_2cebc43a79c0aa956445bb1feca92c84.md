
![](img/9e6e9e36f563ac48315f3ea17a73b769_134_0.png)

As with NTSTATUS values, it's rarely necessary to parse the **HRESULT** and examine the individual fields. Standard **HRESULT** values are defined in header files and described on method reference pages. By convention, success codes are assigned names that begin with **S_** and failure codes with **E_**. For example, **S_OK** is the standard **HRESULT** value for simple success.

It's important not to think of **HRESULT** as error values. Methods often have multiple return values for success and for failure. **S_OK** is the usual return value for success, but methods sometimes return other success codes, such as **S_FALSE**.

The severity value is all that is needed to determine whether the method simply succeeded or failed. Rather than parse the **HRESULT** to get the Severity value, COM provides two macros that work much like the **NT_SUCCESS** macro that is used to check **NTSTATUS** values for success or failure. For an **HRESULT** return value of **hr**:

```
FAILED(hr)
    Returns TRUE if the Severity code for hr indicates
    failure and FALSE if it indicates success.

SUCCEEDED(hr)
    Returns FALSE if the Severity code for hr indicates
    failure and TRUE if it indicates success.
```

You can examine the **HRESULT**'s return code to determine whether a failure is actionable. Usually, you just compare the returned **HRESULT** to the list of possible return values on the method's reference page. However, be aware that those lists are often incomplete. They typically have only those **HRESULT**s that are specific to the method or standard **HRESULT**s that have some method-specific meaning. The method might also return other **HRESULT**s.

Always test for simple success or failure with the **SUCCEEDED** or **FAILED** macros, whether or not you test for specific **HRESULT** values. Otherwise, for example, if you test for success by comparing the **HRESULT** to **S_OK** and the method unexpectedly returns **S_FALSE**, your code will probably fail.

Although **NTSTATUS** and **HRESULT** are similar, they are not interchangeable. Occasionally, information in the form of an **NTSTATUS** value must be returned as an **HRESULT**. In that case, use the **HRESULT_FROM_NT** macro to convert the **NTSTATUS** value into an equivalent **HRESULT**. However, do not use this macro for an **NTSTATUS** value of **STATUS_SUCCESS**. Instead, return the **S_OK HRESULT** value. If you need to return a Windows error value, you can convert it to an **HRESULT** with the **HRESULT_FROM_WIN32** macro.

## 5.2 Using UMDF COM Objects

A process that uses a COM object is known as a COM client. Both UMDF drivers and the UMDF run-time function as COM clients. UMDF drivers interact with UMDF run time by using UMDF-provided COM objects. For example, the UMDF device object represents the device, and drivers can use the object for tasks such as setting or retrieving the device's Plug and Play state.

The UMDF run time interacts with drivers through the driver-provided COM-based callback objects. For example, a driver can create one or more queue callback objects to handle I/O requests. The UMDF run time uses those objects to pass requests to the driver.

After you get a pointer to an interface, you can call the interface methods by using the same syntax that is used for a pointer to a C++ method. For example, if **pWdfRequest** is a pointer to an **IWDFIoRequest** interface, the following code is an example of how to invoke the interface's **Send** method:

```
HRESULT hr;

hr = pWdfRequest->Send( m_pUsbTargetDevice,

WDR_REQUEST_SEND_OPTION_SYNCHRONOUS,

0);
```

The method's return value is an HRESULT, a typical return type for COM methods. HRESULT is similar to the NTSTATUS type that Kernel Mode Drivers use as a return value and is used in much the same way. It is important not to think of HRESULT as error values. Methods sometimes have multiple return values for success as well as for failure. You can determine the result of calling a method by comparing the returned HRESULT to the list of possible values in the reference documentation. However, be aware that these lists are not always complete. Use the error-checking macros that are discussed shortly to ensure that you do not miss a possible return value.

You can also test an HRESULT for simple success or failure. COM provides two macros for that purpose that work much like the NT_SUCCESS macro. For an HRESULT return value of hr:

- FAILED(hr) returns TRUE for failure and FALSE for success.

- SUCCEEDED(hr) returns FALSE for failure and TRUE for success.

Although NTSTATUS and HRESULT are similar, they are not interchangeable. Occasionally, information in the form of an NTSTATUS value must be returned as an HRESULT. In that case, you can use the HRESULT_FROM_NT macro to convert the NTSTATUS into an equivalent HRESULT. Do not use this macro for an NTSTATUS value of STATUS_SUCCESS. In that case, return the S_OK HRESULT value.

### 5.2.1 Obtaining an Interface on a UMDF Object

You can obtain an interface on a UMDF object in one of three ways:

- The UMDF run time passes an interface pointer in to one of the driver's callback methods.

- The driver creates a new WDF object by calling a UMDF object creation method.

- The driver calls IUnknown::QueryInterface to request a new interface from an existing WDF object.

You can also receive an Interface through a Driver Method. The first case is the simplest. For example, when the UMDF run time calls a driver's IDriverEntry::OnDeviceAdd method, it passes a pointer to the device object's IWDFDriver interface.

The following example shows this activity:

```
HRESULT CMyDriver::OnDeviceAdd(
    __in IWDFDriver *FxWdfDriver,
    __in IWDFDeviceInitialize *FxDeviceInit
    )
{
    // Install the driver in the device stack
}
```

You can then use **FxWdfDriver** to access the methods on the driver object's **IWDFDriver** interface. Do not release **FxWdfDriver** when you are finished with it. The caller ensures that the object remains valid during the scope of the method call.

Another way to create a WDF object is by calling the appropriate UMDF object creation method. For example, to create a request object, call the UMDF device object's **IWDFDevice::CreateRequest** method. If you look at the UMDF reference in the Windows Driver Kit (WDK), you will find syntax like that for **IWDFDevice::CreateRequest**:

```
HRESULT CreateRequest(
    IN IUnknown* pCallbackInterface,
    IN IUnknown* pParentObject,
    OUT IWDFIoRequest** ppRequest
    );
```

**ppRequest** is an **OUT** parameter that provides an address at which the **CreateRequest** method can store a pointer to the newly created request object's **IWDFObject** interface. The following procedure and sample show how to handle such parameters, by using a call to **CreateRequest** by the UMDF's **fx2_driver** sample as an example.

We would declare a variable, **pWdfRequest**, to hold a pointer to **IWDFIoRequest**.

Then we would pass a reference to **pWdfRequest** to **CreateRequest** as follows:

```
IWDFIoRequest *pWdfRequest = NULL;
...
hr = m_pFxDevice->CreateRequest ( NULL, NULL, &pWdfRequest );
```

When **CreateRequest** returns, **pWdfRequest** holds a pointer to an **IWDFIoRequest** interface. When the caller has finished with **pWdfRequest**, it should release the interface pointer by calling **IUnknown::Release**.

Another approach is to call QueryInterface to request a new interface. Objects can expose more than one interface. Sometimes, you have a pointer to one interface and need a pointer to another interface on the same object. In that case, call IUnknown::QueryInterface to request the desired pointer. Pass QueryInterface the IID of the desired interface and the address of the interface pointer, and QueryInterface returns the requested pointer. When the caller is finished with the interface pointer, the caller should release it. The following is an example:

```
VOID CMyDevice::StartTarget ( IWDFIoTarget * pTarget)
{
    IWDFIoTargetStateManagement * pStateMgmt = NULL;
    HRESULT hrQI =
        pTarget->QueryInterface(IID_PPV_ARGS(&pStateMgmt));
    --
}
```

This example requests an IWDFIoTargetStateManagement interface pointer from the UMDF's I/O target object. It uses the IID_PPV_ARGS macro—declared in objbase.h—which takes an interface pointer and produces the correct arguments for QueryInterface.

QueryInterface belongs to the IUnknown interface. However, as shown earlier, there is no need to have an explicit pointer to an object's IUnknown interface to call QueryInterface. All interfaces inherit from IUnknown, so you can use any interface to call QueryInterface.

### 5.2.2 Reference Counting

Unlike C++ objects, a client does not directly manage the lifetime of a COM object. Instead, a COM object maintains a reference count on itself. When a client creates a new object with an object-creation method, the object has a reference count of 1. Each time the client requests an additional interface on the object, the object increments the reference count. When a client is finished with an interface, it releases the interface pointer, which decrements the reference count. When all the interface pointers on the object have been released, the reference count is zero and the object destroys itself.

You must be extremely careful about handling reference counts when you use or implement COM objects. Although clients do not explicitly destroy COM objects, there is no garbage collection to take care of the problem automatically as there is with managed code. A common
