not have Office installed. The process running on the server passes the path for the needed document into the ServerDocument's constructor and then uses the CachedDataHostItem class and the CachedDataItem class to obtain either the schema or the XML or both from the document's data island.

As long as the target computer has the VSTO runtime installed, the following code could be used to access the purchase order data from a server-side purchase order spreadsheet.

Click here to view code image

```
string poFile = @"C:\ServerData\po39233202.xls";
ServerDocument poDoc = null;
poDoc = new ServerDocument(poFile);
CachedDataHostItem dataHostItem =
sdl.CachedData.HostItems["ExcelWorkbook1.DataSheet1'"]
CachedDataItem dataCache =
dataHostItem.CachedData["CachedPO"];
//The dataCache.Xml property will contain the XML
//from the specified data island
```

Using the dataCache.Xml property, you can now deserialize back into the source data type, view the data, and so on.

# Extending Office with Webpages

We have so far focused on writing extensions to the Office client applications through the traditional “add-in” notion: you use the usercontrol/Office project Item approach to design a user interface and code logic that is hosted within the target Office client app. In this last section, we cover a final project type —“App for Office”—that follows the same solution pattern but instead of using client technology allows you to write webpages that are then hosted within Office.

# Starting with the App for Office Project Template

The first step to getting started with an App for Office project is to create a new project and select the App for Office project template (see Figure 22.17).