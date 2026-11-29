
There are two main sections of code for this example. The first processes the event MMC requests. The second displays the requested data. In most circumstances, you could combine these two tasks into one method call. However, MMC uses a callback mechanism to display items within the Result View Pane. Each item is processed on a column-by-column basis. The callback function will need to detect the current column and provide only the string required for that column, rather than fill in all of the columns at one time. Add the following source code (in bold type) to the MMCN_SHOW event handler in the CCompNameData::Notify() method.

```
switch (event)
{
case MMCN_SHOW:
{
RESULTDATAITEM Item; // Result data variable.

CComQIPtr<IResultData,
&IID_IResultData> spResultData(spConsole);

// Create two headers.
spHeader->InsertColumn(0, L"Name Type", 0, 250);
spHeader->InsertColumn(1, L"Name Value", 0, 150);

// Initialize the result data variable.
memset(&Item, 0, sizeof(RESULTDATAITEM));

// Create entries required for first item. Include
// constants for relevant items in mask. Make sure
// you use a callback for strings. Set the image to
// the 16 X 16 pixel image.
Item.mask = RDI_STR | RDI_IMAGE | RDI_PARAM;
Item.str = MMC_CALLBACK;
Item.nImage = 0;
Item.lParam = 0;
Item.nCol = 0;

// Display the first item.
spResultData->InsertItem(&Item);

// Modify lParam member for second query.
Item.lParam = 1;

// Display the second item.
spResultData->InsertItem(&Item);

// Perform the same two steps for subsequent items.
Item.lParam = 2;
spResultData->InsertItem(&Item);
Item.lParam = 3;
spResultData->InsertItem(&Item);
Item.lParam = 4;
spResultData->InsertItem(&Item);
Item.lParam = 5;
spResultData->InsertItem(&Item);
Item.lParam = 6;
spResultData->InsertItem(&Item);
Item.lParam = 7;
spResultData->InsertItem(&Item);

hr = S_OK;
break;
}
case MMCN_EXPAND:
```

Responding to MMC's request to show the component's data is straightforward. The code begins by adding two headers to the MMC display. It doesn't matter what view MMC is currently using; you'll definitely want the headers available if the user decides to use the Detail view, rather than one of the other views like Large Icon. In fact, the Detail view is the only useful view for this component, since the other views hide the data and we haven't implemented a dialog that could be used to display the data instead.

Once the two column headings are displayed, the next step is to initialize the RESULTDATAITEM data structure variable, Item. Notice that this is accomplished in three steps. First, the RESULTDATAITEM sets aside the memory required for the data structure. Second, the call to the memset() function zeroes the memory. Then, the code fills the data structure elements in. A special data structure element named mask contains constants that indicate which of the other data structure elements contain information. In this case, we'll use the str, nImage, and lParam data members to hold information. You'll also initialize nCol to 0 to ensure the component starts displaying information at the right column.

Notice that the str input value is MMC_CALLBACK. The Microsoft documentation seems to say you could place a string in this data member if the output consists of a single column of data, rather than rely on a callback function. However, it's safer and more flexible to rely on a callback function. You must use a callback function when displaying more than one column of data.

Adding the data to the MMC display comes next. You'll use the InsertItem() method to add new data items to the display. This method requires a single argument as input and a pointer to the item that you want to add, which must be a RESULTDATAITEM data structure. There are also methods for removing and modifying existing items should you wish to do so.

The rest of the code performs two tasks. First, it places a new value in lParam to indicate which kind of data to display. Second, it uses InsertItem() to add the item to the display.

The ATL COM AppWizard doesn't automatically provide a callback function to use for displaying the items on screen, so you'll need to add it. However, you must add the callback function, GetDisplayInfo(), to the class that implements either the IComponent or the IComponentTImpl interfaces. If you use the ATL COM AppWizard that's provided with Visual C++, then you'll find this interface in the `C<Component Name>Component` class. However, this interface could appear anywhere (as witnessed by the Microsoft examples provided with products like MSDN). Since there isn't any consistent place for this interface to appear, you'll need to check your source code before adding the GetDisplayInfo() function.

Once you do find the code that implements the IComponent or IComponentTImpl interface, right-click on the class folder and choose Add Function from the context menu. You'll see a 'Welcome to the Add Member Function Wizard' dialog. Type STDMETHODIMP in the Return Type field and GetDisplayInfo in the Function Name field. You'll need to add one parameter with a RESULTDATAITEM* parameter type and pResultItem as the parameter name. Click Finish and Visual C++ will add the function to class for you. Double-click the new GetDisplayInfo entry in ClassView. Here's the code you'll need to implement the new member function.

```
STDMETHODIMP CComNameComponent::GetDisplayInfo
(RESULTDATAITEM *pResultItem)
{
CString oComputerName; // Buffer to hold computer name data.
ULONG ulBufferSize = MAX_COMPUTERNAME_LENGTH + 1;

// If the caller sent some information.
if (pResultItem)

// If that information contains a string.
if (pResultItem->mask & RDI_STR)
{

// Check which string the caller is requesting.
switch (pResultItem->lParam)
{
case 0:

// Display the NetBIOS name item.
if (pResultItem->nCol == 0)
pResultItem->str = (LPOLESTR)L"NetBIOS Name";
else
{

// See if there is a NetBIOS name for this item.
if (GetComputerNameEx(
ComputerNameNetBIOS,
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

case 1:

    // Display the DNS Host name item.
    // if (pResultItem->nCol == 0)
    if (pResultItem->nCol == 0)
    pResultItem->str = (LPOLESTR)L"DNS Host Name";
    else
    {

    // See if there is a DNS Host name for this item.
    if (GetComputerNameEx(
        ComputerNameDnsHostname,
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

case 2:

// Display the DNS Domain item.
if (pResultItem->nCol == 0)
pResultItem->str = (LPOLESTR)L"DNS Domain";
else
{

// See if there is a DNS Domain for this item.
if (GetComputerNameEx(
ComputerNameDnsDomain,
oComputerName.GetBuffer(MAX_COMPUTERNAME_LENGTH + 1),
&ulBufferSize))
{

// Release the string buffer.
oComputerName.ReleaseBuffer(-1);
}

// Convert buffer contents to an OLE string.
USES_CONVERSION;
pResultItem->str = T2BSTR(oComputerName.GetBuffer(40));
}

// If not, display a failure string.
else
pResultItem->str = (LPOLESTR)L"Value Not Available";
}
break;

case 3:

// Display the Fully Qualified DNS Host name item.
if (pResultItem->nCol == 0)
pResultItem->str =
(LPOLESTR)L"DNS Host Name (Fully Qualified)";
else
{
    // See if there is a Fully Qualified
    // DNS Host name for this item.
    if (GetComputerNameEx(
        ComputerNameDnsFullyQualified,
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

case 4:

// Display the Physical NetBIOS name item.
if (pResultItem->nCol == 0)
    pResultItem->str = (LPOLESTR)L"NetBIOS Name (Physical)";
else
{
    // See if there is a Physical NetBIOS name for this item.
    if (GetComputerNameEx(
        ComputerNamePhysicalNetBIOS,
        oComputerName.GetBuffer(MAX_COMPUTERNAME_LENGTH + 1),
        &ulBufferSize))
    {
        // Release the string buffer.
        oComputerName.ReleaseBuffer(-1);

        // Convert buffer contents to an OLE string.
```
