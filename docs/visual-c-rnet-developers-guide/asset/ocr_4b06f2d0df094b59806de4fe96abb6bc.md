```
// Display the Physical DNS Domain name item.
if (pResultItem->nCol == 0)
    pResultItem->str = (LPOLESTR)L"DNS Domain (Physical)";
else
{

    // See if there is a Physical
    // DNS Domain name for this item.
    if (GetComputerNameEx(
        ComputerNamePhysicalDnsDomain,
        oComputerName.GetBuffer(MAX_COMPUTERNAME_LENGTH + 1),
        &ulBufferSize))
    {
        // Release the string buffer.
        oComputerName.ReleaseBuffer(-1);

        // Convert buffer contents to an OLE string.
        USES_CONVERSION;
        pResultItem->str = T2BSTR(oComputerName.GetBuffer(40));
    }
    // If not, display a failure string.
    else
        pResultItem->str = (LPOLESTR)L"Value Not Available";
}
break;

case 7:

// Display the Physical Fully Qualified DNS Host name item.
if (pResultItem->nCol == 0)
    pResultItem->str =
    (LPOLESTR)L"DNS Host Name (Fully Qualified & Physical)";
else
{

    // See if there is a Physical Fully Qualified
    // DNS Host name for this item.
    if (GetComputerNameEx(
        ComputerNamePhysicalDnsFullyQualified,
```