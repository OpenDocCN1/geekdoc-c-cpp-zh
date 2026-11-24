```
protected override void OnLaunched(LaunchActivatedEventArgs args)
{
    TextBlock txtblk = new TextBlock
    {
        Text = "Stripped-Down Windows 8",
        FontFamily = new FontFamily("Lucida sans Typewriter"),
        FontSize = 96,
        Foreground = new SolidColorBrush(Colors.Red),
        HorizontalAlignment = Windows.UI.Xaml.HorizontalAlignment.Center,
        VerticalAlignment = Windows.UI.Xaml.VerticalAlignment.Center
    };
    Window.Current.Content = txtblk;
    Window.Current.Activate();
}
}
```

That's all you need (and obviously much less if you want default properties on the `TextBlock`). The static `Main` method is the entry point and that creates a new `App` object and starts it going, and the `OnLaunched` override creates a `TextBlock` and makes it the content of the application's default window.

I won't be pursuing this approach to creating Metro style applications in this book, but obviously it works.