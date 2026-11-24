
```csharp
{
    AppSettings appSettings = DataContext as AppSettings;

    if (appSettings != null)
    {
        foreach (UIElement child in orientationRadioButtonGrid.Children)
        {
            EditOrientationRadioButton radiobutton = child as EditOrientationRadioButton;
            radiobutton.IsChecked =
                appSettings.EditOrientation == radioButton.EditOrientationTag;
        }
    }

    // Set EditOrientation based on checked RadioButton
    void OnOrientationRadioButtonChecked(object sender, RoutedEventArgs args)
    {
        AppSettings appSettings = DataContext as AppSettings;
        EditOrientationRadioButton radiobutton = sender as EditOrientationRadioButton;

        if (appSettings != null)
            appSettings.EditOrientation = radioButton.EditOrientationTag;
    }
}
```

The display of the dialog is very similar to the MetroPad programs:

Project: XamlCruncher | File: BlankPage.xaml.cs (excerpt)

```csharp
public sealed partial class BlankPage : Page
{
    ...

    void OnOptionsAppBarButtonClick(object sender, RoutedEventArgs args)
    {
        SettingsDialog settingsDialog = new SettingsDialog();
        settingsDialog.DataContext = appSettings;

        Popup popup = new Popup
        {
            Child = settingsDialog,
            IsLightDismissEnabled = true
        };

        settingsDialog.SizeChanged += (dialogSender, dialogArgs) =>
        {
            popup.VerticalOffset = this.ActualHeight - settingsDialog.ActualHeight
                - this.BottomAppBar.ActualHeight - 24;
            popup.HorizontalOffset = 24;
        };

        popup.Closed += OnPopupClose;
        popup.IsOpen = true;
    }
}
```

```csharp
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

## Beyond the Windows Runtime

Earlier I mentioned some limitations to the XAML that you can enter in XamlCruncher. Elements cannot have their events set, because events require event handlers and event handlers must be implemented in code. Nor can the XAML contain references to external classes or assemblies.

However, the parsed XAML runs in the XamlCruncher process, which means that it does have access to any classes that XamlCruncher has access to, including the custom classes I created for the program. Here's a piece of XAML that includes a namespace declaration for local. This enables it to use the SplitContainer and nests two instances of it:

```xml
<Page xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
          xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
          xmlns:local="using:XamlCruncher"
          xmlns:localSplitters="local:Splitters"
          local:SplitContainer.Orientation="Vertical">
        <local:SplitContainer.Children>
            <localSplitters:HorizontalSplitter>
                <localSplitter:HorizontalSplitter.Children>
                    <localSplitter:Splitter.Children>
                        <Image Source="http://www.charlespetzold.com/pdnet/Petzold OldPhoto.jpg" />
                    </localSplitter:Splitter.Children>
                </localSplitter:HorizontalSplitter.Children>
            </localSplitters:HorizontalSplitter>
            <localSplitters:HorizontalSplitter>
                <localSplitter:HorizontalSplitter.Children>
                    <localSplitter:Splitter.Children>
                        ...
                    </localSplitter:Splitter.Children>
                </localSplitter:HorizontalSplitter.Children>
            </localSplitters:HorizontalSplitter>
        </local:SplitContainer.Children>
</Page>
```

![](img/9d61d99743d35bdf4f16b955a5508be2_291_0.png)

> > For a long time I used to go to bed early, sometimes...
> > had put out my
> > candle, my eyes would
> > close so quickly that I
> > had not even time to
> > say 'I'm going to
> > sleep.' And here I was
> > an hour later the
> > thought that it was time
> > to go to sleep; I would
> > wake up; I would
> > pick up the book
> > which I thought I had
> > just read, I thought I had
> > just read, my eyes had
> > closed over the book
> > and I was still in
> > the light; I had
> > turned off the light,
> > the time, while I was
> > asleep, or what I had
> > been doing.

This piece of XAML is among the downloadable code for this chapter, as is the XAML used for the earlier screen shots.

This is interesting, because it means that XamlCruncher really can go beyond the Windows Runtime and let you experiment with custom classes.

More to come.

## Author Bio

![](img/9d61d99743d35bdf4f16b955a5508be2_292_0.png)

Charles Petzold began programming for Windows 27 years ago with beta versions of Windows 1. He wrote the first articles about Windows programming to appear in a magazine and wrote one of the first books on the subject, Programming Windows, first published in 1988. Over the past decade, he has written seven books on .NET programming, including the recent Programming Windows Phone 7 (Microsoft Press, 2010), and he currently writes a column on touch-oriented user interfaces for MSDN Magazine. Petzold’s books also include Code: The Hidden Language of Computer Hardware and Software (Microsoft Press, 1999), a unique exploration of digital technologies, and The Annotated Turing: A Guided Tour through Alan Turing’s Historic Paper on Computability and the Turing Machine (Wiley, 2008). His website is www.charlespetzold.com.

## What do you think of this book?

We want to hear from you!
To participate in a brief online survey, please visit:

microsoft.com/learning/booksurvey

Tell us how well this book meets your needs—what works effectively, and what we can do better. Your feedback will help us continually improve our books and learning resources for you.

Thank you in advance for your input!

![](img/9d61d99743d35bdf4f16b955a5508be2_293_0.png)
