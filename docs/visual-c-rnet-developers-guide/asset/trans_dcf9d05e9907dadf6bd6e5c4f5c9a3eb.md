

本示例包含两个主要的代码部分。第一部分处理 MMC 请求的事件。第二部分显示请求的数据。在大多数情况下，您可以将这两个任务合并为一个方法调用。但是，MMC 使用回调机制在结果视图窗格中显示项目。每个项目按列逐列处理。回调函数需要检测当前列，并仅提供该列所需的字符串，而不是一次性填充所有列。将以下源代码（加粗形式）添加到 CCompNameData::Notify() 方法的 MMCN_SHOW 事件处理程序中。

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

响应 MMC 显示组件数据的请求非常简单。代码首先向 MMC 显示添加两个标题。无论 MMC 当前使用什么视图，如果用户决定使用详细信息视图，而不是大图标等其他视图之一，您肯定希望标题可用。事实上，详细信息视图是此组件唯一有用的视图，因为其他视图隐藏了数据，我们也没有实现可用于显示数据的对话框。

显示两个列标题后，下一步是初始化 RESULTDATAITEM 数据结构变量 Item。请注意，这分三步完成。首先，RESULTDATAITEM 为数据结构预留所需内存。其次，调用 memset() 函数将内存清零。然后，代码填充数据结构元素。名为 mask 的特殊数据结构元素包含常量，指示其他哪些数据结构元素包含信息。在此示例中，我们将使用 str、nImage 和 lParam 数据成员来保存信息。您还将把 nCol 初始化为 0，以确保组件从正确的列开始显示信息。

请注意，str 输入值为 MMC_CALLBACK。Microsoft 文档似乎表明，如果输出由单列数据组成，您可以将字符串放在此数据成员中，而不是依赖回调函数。但是，依赖回调函数更安全、更灵活。显示多列数据时，必须使用回调函数。

接下来是将数据添加到 MMC 显示。您将使用 InsertItem() 方法向显示添加新数据项。该方法需要一个输入参数，即指向要添加的项目的指针，该项目必须是 RESULTDATAITEM 数据结构。还有用于删除和修改现有项目的方法，如果您希望这样做的话。

代码的其余部分执行两个任务。首先，它在 lParam 中放置一个新值，以指示要显示哪种数据。其次，它使用 InsertItem() 将项目添加到显示中。

ATL COM 向导不会自动提供用于在屏幕上显示项目的回调函数，因此您需要自行添加。但是，您必须将回调函数 GetDisplayInfo() 添加到实现 IComponent 或 IComponentTImpl 接口的类中。如果您使用的是 Visual C++ 提供的 ATL COM 向导，则会在 `C<Component Name>Component` 类中找到此接口。但是，此接口可能出现在任何位置（MSDN 等产品提供的 Microsoft 示例即可证明）。由于此接口出现的位置没有统一规范，因此在添加 GetDisplayInfo() 函数之前，您需要先检查源代码。

找到实现 IComponent 或 IComponentTImpl 接口的代码后，右键单击类文件夹，并从上下文菜单中选择“添加函数”。您将看到“添加成员函数向导”欢迎对话框。在“返回类型”字段中键入 STDMETHODIMP，在“函数名”字段中键入 GetDisplayInfo。您需要添加一个参数，参数类型为 RESULTDATAITEM*，参数名为 pResultItem。单击“完成”，Visual C++ 将为您将该函数添加到类中。在 ClassView 中双击新的 GetDisplayInfo 条目。以下是实现新成员函数所需的代码。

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

