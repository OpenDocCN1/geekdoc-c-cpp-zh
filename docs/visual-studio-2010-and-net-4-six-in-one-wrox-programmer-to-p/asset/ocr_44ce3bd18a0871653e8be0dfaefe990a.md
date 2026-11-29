However, when the user clicks on the image, the custom `onCommand` event handler function (that is assigned in the `dv:oncommand` attribute) is called, and the `ShowFlag` command name and the current data item are passed to it as a command argument. Here you can see how this custom event handler is implemented:

```
```javascript
function onCommand(sender, e)
{
    switch(e.get_commandName())
    {
        case "Select":
            // Let the DataView handle selection.
            return;
        case "ShowFlag":
            var country = e.get_commandArgument();
            var img = $get("imgLargeFlag");
            img.src = String.format("*./images/flag_{0}.gif", country.Code);
            img.alt = country.Name;
    }
}
```
```

Code file [3-AjaxLibrary/09-DataViewCustomCommand.htm] available for download at Wrox.com

This method is called when the user clicks on a country name or a flag thumbnail. That means this method is called even for the built-in Select command, so you must write your code to prepare to handle multiple types of events. Just like on the server side, the event handler receives two parameters: the sender that contains a reference to the DataView control, and the e that contains event specific parameters. The e is of type Sys.CommandEventArgs that inherits from Sys.CancelEventArgs, and has the following properties:

+   - cancel
+   - commandName
+   - commandArgument
+   - commandSource

If you set the cancel property to true (via its set_cancel wrapper method) in the “Select” case branch, you can prevent the default behavior, and the clicked item will not be selected and highlighted. The commandName and commandArgument behave just like their server-side counterparts. You can get the values you set with the sys:command and sys:commandargument attributes. The commandSource contains a reference to a Sys.UI.DomElement that wraps the HTML element that is clicked by the user.

In this example, if the user clicks on a country name or a thumbnail image, the onCommand event handler is called for both cases. In the event handler, the command name is queried, and custom code is executed only for the ShowFlag event. In this case, you get the current record (that is passed as $dataItem in the commandArgument property) and use its values to display the large flag in the imgLargeFlag image outside the DataView.

In addition to the command event, the DataView raises additional events while the content is being rendered:

+   - The fetchSucceeded and the fetchFailed events are raised when the DataView successfully loaded the source data, or if the loading failed.