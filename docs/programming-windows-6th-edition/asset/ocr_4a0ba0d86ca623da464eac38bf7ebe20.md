Look at the interesting way that the constructor sets a Tapped handler for the Page. Normally it would attach the event handler like so:

```
this.Tapped += OnPageTapped;
```

In that case, the OnPageTapped handler would not get a Tapped event originating with the TextBlock because the TextBlock handler sets Handled to true. Instead, it attaches the handler with a method named AddHandler:

```
this.AddHandler(UIElement.TappedEvent,
new TappedEventHandler(OnPageTapped),
true);
```

AddHandler is defined by UIElement, which also defines the static UIElement.TappedEvent property. This property is of type RoutedEvent.

Just as a property like FontSize is backed by a static property named FontSizeProperty of type DependencyProperty, a routed event such as Tapped is backed by a static property named TappedEvent of type RoutedEvent. RoutedEvent defines nothing public on its own; it mainly exists to allow an event to be referenced in code without requiring an instance of an element.

The AddHandler method attaches a handler to that event. The second argument of AddHandler is defined as just an object, so creating a delegate object is required to reference the event handler. And here's the magic: set the last argument to true if you want this handler to also receive routed events that have been flagged as Handled.

The AddHandler method isn't used often, but when you need it, it can be very useful.

# Input, Alignment, and Backgrounds

I have just one more, very short program in the RoutedEvents series to make a couple important points about input events.

The XAML file for RoutedEvents7 has just one TextBlock and no event handlers defined:

Project: RoutedEvents7 | File: BlankPage.xaml (excerpt)

```
<Page ...
FontSize="48">
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
<TextBlock Text="Hello, Windows 8!"
Foreground="Red" />
</Grid>
</Page>
```

The absence of HorizontalAlignment and VerticalAlignment settings on the TextBlock cause it to appear in the upper-left corner of the Grid.