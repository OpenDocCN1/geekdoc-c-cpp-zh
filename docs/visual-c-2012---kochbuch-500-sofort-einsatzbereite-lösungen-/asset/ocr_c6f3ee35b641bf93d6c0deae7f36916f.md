# Windows Store Apps

HINWEIS: Wenn im folgenden Kapitel von "Apps" die Rede ist, sind damit die "Windows Store Apps" gemeint, konventionelle Anwendungen (Windows Forms/WPF) bezeichnen wir weiterhin mit "Applikation" oder "Anwendung".

# R146 Den App-Aufbau verstehen und ändern

Wer bereits einen Blick in die Datei App.xaml.cs geworfen hat, wird auch das "Hauptprogramm" der App in Form der Methode OnLaunched gefunden haben:

```
protected override void OnLaunched(LaunchActivatedEventArgs args)
{
    Frame rootFrame = Window.Current.Content as Frame;

    if (rootFrame == null)
    {
        rootFrame = new Frame();

        if (args.PreviousExecutionState == ApplicationExecutionState.Terminated)
        {
            Window.Current.Content = rootFrame;
        }

        if (rootFrame.Content == null)
        {
            if (!rootFrame.Navigate(typeof(MainPage), args.Arguments))
                throw new Exception("Failed to create initial page");
        }

        Window.Current.Activate();
    }
...
```

An dieser Stelle werden WPF-Programmierer vielleicht stutzen, sind doch bis zur sichtbaren Page mehrere Schichten dazwischen geschoben. Im Einzelnen passiert Folgendes: