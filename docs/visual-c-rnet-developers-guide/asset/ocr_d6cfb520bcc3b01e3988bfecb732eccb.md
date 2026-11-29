| Interface | Required/Optional | Description |
|---|---|---|
| IComponent | Required | Allows MMC to communicate with your component. Override the methods in this interface to provide a unique implementation of the Result View Pane. The two most commonly overridden methods are Initialize() and GetDisplayInfo(). This interface corresponds to the 'view' level of Microsoft's document/view architecture. Most snap-ins use this interface to modify the MMC Result View Pane. |
| IComponentData | Required | Allows MMC to communicate with your component. Override the default methods to allow MMC to work with the data provided by your component. This interface corresponds to the 'document' level of Microsoft's document/view architecture. Most snap-ins use this interface to modify the MMC Scope Pane. |
| IExtendContextMenu | Optional | Adds new entries to a context menu. |
| IExtendControlbar | Optional | Adds a custom control bar to MMC. |
| IExtendPropertySheet2 | Optional | Adds property pages to the property sheet for an item. You can also use the methods in this interface to query existing pages and to obtain the watermark and header information for existing property pages. |
| IEnumTASK | Optional | Enumerates the tasks that will get added to a taskpad. Use this interface with the IExtendTaskPad interface. |
| IResultDataCompare | Optional | Compares items in the Result View Pane against one another when they're in sorted order. |
| ISnapinAbout | Optional | Allows the snap-in to display information about itself so that the user can learn more about the snap-in without too much difficulty. This interface isn't required from a strict functionality perspective, but most snap-ins implement it. The information obtained using this interface is simple. For example, MMC can call upon the GetProvider() method to learn who created the snap-in. |
| IResultOwnerData | Optional | Allows you to create virtual lists. While |