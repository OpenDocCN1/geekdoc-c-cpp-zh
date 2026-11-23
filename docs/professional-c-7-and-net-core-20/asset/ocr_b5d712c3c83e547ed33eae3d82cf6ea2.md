```
{
    using (var stream = await file.OpenReadAsync())
    {
        await inkCanvas.InkPresenter.StrokeContainer.LoadAsync(stream);
    }
}
```

When you run the application, as shown in Figure 36-22, it's easy to create a drawing using the pen. In case you don't have a pen, you can also use a finger with your touch device or use the mouse because the InputDeviceTypes property has been configured accordingly.

![](bbox=[0.1, 0.25, 0.88, 0.71])

FIGURE 36-22

# AUTOSUGGEST

The search functionality has some history with Windows. In Windows 8, search functionality was on a charms bar that the user needed to swipe to open. With Windows 10, this was replaced by the SearchBox control. Now, the SearchBox is replaced by the AutoSuggestBox control. This control allows offering suggestions to the user as the user types into the control.

Three events are important with this control. As soon as the user types into the control, the TextChanged event is fired. With the sample code, the onTextChanged handler method is invoked. In cases where