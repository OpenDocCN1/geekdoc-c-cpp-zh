```
// Initialize the COM environment.
OleInitialize(NULL);
```

```
// Get the DoSomething ClassID.
hr = CLSIDFromProgID(OLESTR("DoSomething.SayHello"), &clsid);
if (FAILED(hr))
{
    AfxMessageBox("Retrieval of DoSomething Program ID failed.");
    return;
}
```

```
// Create an instance of the object.
hr = CoCreateInstance(clsid,
    NULL,
    CLSCTX_ALL,
    IID_IUnknown,
    (void**)&punk);
if (FAILED(hr))
{
    AfxMessageBox("Failed to create object.");
    return;
}
```

```
// Gain access to IDispatch.
hr = punk->QueryInterface(IID_IDispatch, (void**)&pdisp);
if (FAILED(hr))
{
    AfxMessageBox("Failed to access IDispatch");
    punk->Release();
    return;
}
```

```
// Get the dispatch ID of the function.
MyFunction = OLESTR("DisplayMsg");
hr = pdisp->GetIDsOfNames(IID_NULL,
    &MyFunction,
    1,
    LOCALE_SYSTEM_DEFAULT,
    &dispid);
```