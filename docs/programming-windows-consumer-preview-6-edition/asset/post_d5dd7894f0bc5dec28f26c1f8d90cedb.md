
Simple: All classes referenced in XAML are allowed to have one (and only one) property that is designated as a “content” property. For this content property, and only this property, property-element tags are not required.

The content property for a particular class is specified as a .NET attribute. Somewhere in the actual class definition of the Panel class (from which Grid derives) is the following ContentProperty attribute:

```csharp
[ContentProperty(Name="Children")]
public class Panel : FrameworkElement
{
    ...
}
```

What this means is simple. Whenever the XAML parser encounters some markup like this:

```xml
<Grid >
    <TextBlock ... />
    <TextBlock ... />
    <TextBlock ... />
</Grid>
```

then it checks the ContentProperty attribute of the Grid and discovers that these TextBlock elements should be added to the Children property.

Similarly, the definition of the UserControl class (from which Page derives) defines the Content property as its content property (which might sound appropriately redundant if you say it out loud):

```csharp
[ContentProperty(Name="Content")]
public class UserControl : Control
{
    ...
}
```

You can define a ContentProperty attribute in your own classes. The ContentPropertyAttribute class required for this is in the Windows.UI.Xaml.Markup namespace.

Unfortunately, the current documentation for the Windows Runtime indicates only when a ContentProperty attribute has been set on a class—look in the Attributes section of the home page for the Panel class, for example—but not what that property actually is! You’ll just have to learn by example and retain by habit.

Fortunately, many content properties are defined to be the most convenient property of the class. For LinearGradientBrush, the content property is GradientStops. Although GradientStops is of type GradientStopCollection, XAML does not require collection objects to be explicitly included. Here’s the excessively wordy form of the LinearGradientBrush syntax:

```xml
<TextBlock Text="Hello, Windows 8!"
    FontSize="96">
    <TextBlock.Foreground>
        <LinearGradientBrush StartPoint="0 0" EndPoint="1 0">
            <LinearGradientBrush.GradientStops>
                <GradientStopCollection>
                    <GradientStop Offset="0" Color="Blue" />
                    <GradientStop Offset="1" Color="Red" />
                </GradientStopCollection>
            </LinearGradientBrush.GradientStops>
        </LinearGradientBrush>
    </TextBlock.Foreground>
</TextBlock>
```

Neither the LinearGradientBrush.GradientStops property elements nor the GradientStopCollection tags are required, so it simplifies to this:

```xml
<TextBlock Name="txtBlk" Text="Hello, Windows 8!"
    FontSize="96">
    <TextBlock.Foreground>
        <LinearGradientBrush StartPoint="0 0" EndPoint="1 0">
            <GradientStop Offset="0" Color="Blue" />
            <GradientStop Offset="1" Color="Red" />
        </LinearGradientBrush>
    </TextBlock.Foreground>
</TextBlock>
```

Now it's difficult to imagine how it can get any simpler and still be valid XML.

It is now possible to rewrite the GradientBrushCode program so that everything is done in XAML:

Project: GradientBrushMarkup | File: BlankPage.xaml (excerpt)

```xml
<Grid>
    <Grid.Background>
        <LinearGradientBrush StartPoint="0 0" EndPoint="1 0">
            <GradientStop Offset="0" Color="Red" />
            <GradientStop Offset="1" Color="Blue" />
        </LinearGradientBrush>
    </Grid.Background>
    <TextBlock Name="txtBlk"
        Text="Hello, Windows 8!"
        FontSize="96"
        FontWeight="Bold"
        HorizontalAlignment="Center"
        VerticalAlignment="Center">
        <TextBlock.Foreground>
            <LinearGradientBrush StartPoint="0 0" EndPoint="1 0">
                <GradientStop Offset="0" Color="Blue" />
                <GradientStop Offset="1" Color="Red" />
            </LinearGradientBrush>
        </TextBlock.Foreground>
    </TextBlock>
</Grid>
```

Even with the property element syntax, it's more readable than the code version. What code illustrates most clearly is how something is built. Markup shows the completed construction.

Here's something to watch out for—suppose you define a property element on a Grid with multiple children:

```xml
<Grid>
    <Grid.Background>
        <SolidColorBrush Color="Blue" />
    </Grid.Background>

    <TextBlock Text="one" />
    <TextBlock Text="two" />
    <TextBlock Text="three" />
</Grid>
```

You can alternatively put the property element at the bottom:

```xml
<Grid>
    <TextBlock Text="one" />
    <TextBlock Text="two" />
    <TextBlock Text="three" />

    <Grid.Background>
        <SolidColorBrush Color="Blue" />
    </Grid.Background>
</Grid>
```

But you can't have some content before the property element and some content after it:

```xml
<!-- This doesn't work! -->
<Grid>
    <TextBlock Text="one" />

    <Grid.Background>
        <SolidColorBrush Color="Blue" />
    </Grid.Background>

    <TextBlock Text="two" />
    <TextBlock Text="three" />
</Grid>
```

Why the prohibition? The problem becomes very apparent when you include the property-element tags for the Children property:

```xml
<!-- This doesn't work! -->
<Grid>
    <Grid.Children>
        <TextBlock Text="one" />
    </Grid.Children>

    <Grid.Background>
        <SolidColorBrush Color="Blue" />
    </Grid.Background>

    <Grid.Children>
        <TextBlock Text="two" />
        <TextBlock Text="three" />
    </Grid.Children>
</Grid>
```

Now it's obvious that the Children property is defined twice with two separate collections, and that's not legal.

## The TextBlock Content Property

As you saw in the WrappedText program in Chapter 1, TextBlock allows you to specify text as content. However, the content property of TextBlock is not the Text property. It is instead a property named Inlines of type InlineCollection, a collection of Inline objects, or more precisely, instances of Inline derivatives. The Inline class and its derivatives can all be found in the Windows.UI.Xaml.Documents namespace. Here's the hierarchy:

- Object
    - DependencyObject
        - TextElement
            - Block
                - Paragraph
            - Inline
                - InlineUIContainer
                - LineBreak
                - Run (defines Text property)
                - Span (defines Inlines property)
                    - Bold
                    - Italic
                    - Underline

These classes allow you to specify varieties of formatted text in a single TextBlock. TextElement defines Foreground and all the font-related properties: FontFamily, FontSize, FontStyle, FontWeight (for setting bold), FontStretch (expanded and compressed for fonts that support it), and CharacterSpacing, and these are inherited by all the descendant classes.

The Block and Paragraph classes are mostly used in connection with a souped-up version of TextBlock called RichTextBlock that I'll discuss in a later chapter. The remainder of this discussion will focus entirely on classes that derive from Inline.

The Run element is the only class here that defines a Text property, and Text is also the content property of Run. Any text content in an InlineCollection is converted to a Run, except when that text is already content of a Run. You can also use Run objects explicitly to specify different font properties of the text strings.

Span defines an Inlines property just like TextBlock. This allows Span and its descendent classes to be nested. The three descendent classes of Span are shortcuts. For example, the Bold class is equivalent to Span with the FontWeight attribute set to Bold.

As an example, here's a TextBlock with a small Inlines collection using the shortcut classes with nesting:

```xml
<TextBlock>
  Text in <Bold></Bold> and <Italic></Italic> and
  <Bold><Italic>bold italic</Italic></Bold>
</TextBlock>
```

As this is parsed, all those pieces of loose text are converted to Run objects, so the Inlines collection of the TextBlock contains six instances: instances of Run, Bold, Run, Italic, Run, and Bold. The Inlines collection of the first Bold item contains a single Run object as does the Inlines collection of the first Italic item. The Inlines collection of the second Bold item contains an Italic object, whose Inlines collection contains a Run object.

The use of Bold and Italic with a TextBlock demonstrates clearly how the syntax of XAML is based on the classes and properties that support these elements. It wouldn't be possible to nest an Italic tag in a Bold tag if Bold didn't have an Inlines collection.

Here's a somewhat more extensive TextBlock that shows off more formatting features:

Project: TextFormatting | File: BlankPage.xaml (excerpt)

```xml
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
  <TextBlock Width="400"
             FontSize="24"
             TextWrapping="Wrap"
             HorizontalAlignment="Center"
             VerticalAlignment="Center">
        Here is text in a
        <Run FontFamily="Times New Roman">Times New Roman</Run> font,
        as well as text in a
        <Run FontSize="36">36-pixel</Run> height.
        <LineBreak />
        <LineBreak />
        <LineBreak />
        <Bold>Bold</Bold> and here is some
        <Italic>Italic</Italic> and here is some
        <Underline>Underline</Underline> and here is some
        <Bold><Italic><Underline>bold italic underline and
        <Span FontSize="36">bigger and</Span> as well</Span>
        <Underline><Italic><Bold>.</Bold></Italic></Underline>.
      </TextBlock>
    </Grid>
```

The TextBlock is given an explicit 400-pixel width so that it doesn't sprawl too wide. Individual Run elements can always be used to format pieces of text as shown in the first several lines in this paragraph, but if you want nested formatting—and particularly in connection with the shortcut classes—you'll want to switch to Span and its shortcut derivatives:
