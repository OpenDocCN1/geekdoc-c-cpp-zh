```
async void OnPopupClose(object sender, object args)
{
    try
    {
        await appSettings.SaveAsync();
    }
    catch (Exception exc)
    {
    }
    this.BottomAppBar.IsOpen = false;
    ...
}
```

The Closed event handler for the Popup saves the updated settings.

What happens if XamlCruncher terminates (either normally or unexpectedly) when the SettingsDialog is still displayed? Well, any changes that the user made to the settings won't be saved. The same goes for a document that was modified, which is potentially a much greater loss.

One of the big "to do" items is to handle the Suspending event of the App object. This event indicates when Windows 8 is suspending an application but also when the application is about to terminate. My thinking now is that the program should save any edited document in the LocalFolder area and then check for the existence of the document the next time the program starts up. One philosophy holds that applications should seem to be continuous experiences even when they are terminated and restarted.

# Beyond the Windows Runtime

Earlier I mentioned some limitations to the XAML that you can enter in XamlCruncher. Elements cannot have their events set, because events require event handlers and event handlers must be implemented in code. Nor can the XAML contain references to external classes or assemblies.

However, the parsed XAML runs in the XamlCruncher process, which means that it does have access to any classes that XamlCruncher has access to, including the custom classes I created for the program. Here's a piece of XAML that includes a namespace declaration for local. This enables it to use the SplitContainer and nests two instances of it: