```
// Output the value to the user record.
hr = pUser->Put(T2BSTR("info"), Output);
if (FAILED(hr))
{
    AfxMessageBox("Failed to output user data.");
    CoUninitialize();
    return hr;
}
```

```
// Make the information permanent.
hr = pUser->SetInfo();
if (FAILED(hr))
{
    AfxMessageBox("Failed to enter data in Active Directory.");
    CoUninitialize();
    return hr;
}
```

```
// Free the string we allocated.
SysFreeString(Output.bstrVal);
}
```

```
CoUninitialize();
return S_OK;
}
```

```
STDMETHODIMP CADLogEntry::ClearLogEntries(BSTR strUserName)
{
    AFX_MANAGE_STATE(AfxGetStaticModuleState());
```

```
IADsUser *pUser;     // Pointer to user object.
CString UserName;    // Name input.
CString LDAPConn;    // LDAP connection to server.
CString OutString;   // Output string.
HRESULT hr;          // Operation result.
VARIANT Output;      // Variant output.
```

```
// Initialize COM.
CoInitialize(NULL);
```