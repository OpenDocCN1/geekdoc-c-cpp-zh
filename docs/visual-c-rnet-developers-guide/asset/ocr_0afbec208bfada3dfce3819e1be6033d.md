```
USES_CONVERSION;

// Create a connection to the server.
UserName = strUserName;
LDAPConn = "LDAP://WinServer/CN=" +
    UserName +
    ",CN=Users,DC=DataCon,DC=domain";
hr = ADsGetObject (T2W(LDAPConn.GetBuffer(256)),
    IID_IADsUser,
    (void**) &pUser);
LDAPConn.ReleaseBuffer(-1);

// If the connection failed, exit.
if (FAILED(hr))
    AfxMessageBox("Failed to create connection.");
else
{
    // Get the user object.
    hr = pUser->GetInfo();
    if (FAILED(hr))
    {
        AfxMessageBox("Failed to get user object.");
        CoUninitialize();
        return hr;
    }
}

// Clear the user login information.
Output.bstrVal = SysAllocString(T2BSTR(""));
Output.vt = VT_BSTR;

// Output the value to the user record.
hr = pUser->Put(T2BSTR("info"), Output);
if (FAILED(hr))
{
    AfxMessageBox("Failed to output user data.");
    CoUninitialize();
    return hr;
}

// Make the information permanent.
```