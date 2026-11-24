As you change the orientation or size of the page, the numbers are updated. This is what makes data bindings so great. Internally, a data binding is notified when a source property changes so that it can change the target property, but the application source code appears to have no event handlers and no moving parts.

Unfortunately, by giving up on the bindings to Run we've also lost the informative arrows. So why do the data bindings work on the Text property of TextBlock but not on the Text property of Run?

It's very simple. The target of a data binding must be a dependency property. This fact is obvious when you define a data binding in code by using the SetBinding method. That's the difference: The Text property of TextBlock is backed by the TextProperty dependency property, but the Text property of Run is not. It's a plain old property that cannot serve as a target for a data binding. The XAML parser probably shouldn't allow a binding to be set on the Text property of Run, but it does.

In Chapter 4 I'll show you how to use a StackPanel to get the arrows back in a version of WhatSize that uses data bindings.

# Timers and Animation

Sometimes a Metro style application needs to receive periodic events at a fixed interval. A clock application, for example, probably needs to update its display every second. The ideal class for this job is DispatcherTimer. Set a timer interval, set a handler for the Tick event, and go.

Here's the XAML file for a digital clock application. It's just a big TextBlock:

```
Project: DigitalClock | File: BlankPage.xaml (excerpt)
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <TextBlock Name="txtblk"
```