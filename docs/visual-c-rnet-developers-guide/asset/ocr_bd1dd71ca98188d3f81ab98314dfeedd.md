```
AllNames = "ComputerNameDnsDomain\\t\\t";
GetCompName(DnsDomain, &RetString);
AllNames = AllNames + CString(RetString);
AllNames = AllNames + "\\r\\nComputerNameDnsFullyQualified\\t\\t";
GetCompName(DnsFullyQualified, &RetString);
AllNames = AllNames + CString(RetString);
AllNames = AllNames + "\\r\\nComputerNameDnsHostname\\t\\t";
GetCompName(DnsHostname, &RetString);
AllNames = AllNames + CString(RetString);
AllNames = AllNames + "\\r\\nComputerNameNetBIOS\\t\\t";
GetCompName(NetBIOS, &RetString);
AllNames = AllNames + CString(RetString);
AllNames = AllNames + "\\r\\nComputerNamePhysicalDnsDomain\\t\\t";
GetCompName(PhysicalDnsDomain, &RetString);
AllNames = AllNames + CString(RetString);
AllNames = AllNames +
"\\r\\nComputerNamePhysicalDnsFullyQualified\\t";
GetCompName(PhysicalDnsFullyQualified, &RetString);
AllNames = AllNames + CString(RetString);
AllNames = AllNames + "\\r\\nComputerNamePhysicalDnsHostname\\t\\t";
GetCompName(PhysicalDnsHostname, &RetString);
AllNames = AllNames + CString(RetString);
AllNames = AllNames + "\\r\\nComputerNamePhysicalNetBIOS\\t\\t";
GetCompName(PhysicalNetBIOS, &RetString);
AllNames = AllNames + CString(RetString);

// Return the result.
*Return = T2BSTR(AllNames);

return S_OK;
}
```

As you can see from the listing, the code for **GetCompName()** isn't that complex. We retrieve the computer name value based on the type of value the user wants to retrieve. Windows supports several levels of network names, so knowing how to retrieve all of them is a real plus. After the code retrieves the computer name value, it returns it to the client. There are a few transitions that take place to ensure application compatibility, but that's about it. Notice that the method uses an odd input value named MYCOMPUTER_NAME_FORMAT. This is an enumeration found in the IDL file. It replicates the COMPUTER_NAME_FORMAT enumeration found in the various C++ header files. Here's the enumeration:

```
typedef enum MYCOMPUTER_NAME_FORMAT
```