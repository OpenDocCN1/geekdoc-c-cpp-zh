```
```xml
</GradientStopCollection>
</LinearGradientBrush.GradientStops>
</TextBlock.Foreground>
</TextBlock>
```
```

And there we have it: a rather complex object expressed entirely in markup.

# # Content Properties

The syntax I've just shown you for instantiating and initializing the LinearGradientBrush is actually a bit more extravagant than what you actually need. You might be persuaded of this fact when you consider that all the XAML files we've seen so far have apparently been missing some properties and elements. Look at this little snippet of markup:

```
```xml
<Page ... >
    <Grid ... >
        <TextBlock ... />
        <TextBlock ... />
        <TextBlock ... />
    </Grid>
</Page>
```
```

We know from working with the classes in code that the TextBlock elements are added to the Children collection of the Grid, and the Grid is set to the Content property of the Page. But where are those Children and Content properties in the markup?

Well, you can include them if you want. Here are the Page.Content and Grid.Children property elements as they are allowed to appear in a XAML file:

```
```xml
<Page ... >
    <Page.Content>
        <Grid.Children>
            <TextBlock ... />
            <TextBlock ... />
            <TextBlock ... />
        </Grid.Children>
    </Page.Content>
</Page>
```
```

This markup is still missing the UIElementCollection object that is set to the Children property of the Grid. That cannot be explicitly included because only elements with parameterless public constructors can be instantiated in XAML files, and the UIElementCollection class is missing that constructor.

The real question is this: Why aren't the Page.Content and Grid.Children property elements required in the XAML file?