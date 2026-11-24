
```
Offset = 1,
 Color = Colors.Blue
 });
 contentGrid.Background = backgroundBrush;
 }
```

The two brushes are created with two different styles of property initialization, but otherwise they’re basically the same. The LinearGradientBrush class defines two properties named StartPoint and EndPoint of type Point, which is a structure with X and Y properties representing a two-dimensional coordinate point. The StartPoint and EndPoint properties are relative to the object to which the brush is applied based on the standard winding coordinate system: X values increase to the right and Y values increase going down. The relative point (0, 0) is the upper-left corner and (1, 1) is the lower-right corner, so the brush gradient extends along an imaginary line between these two points, and all lines parallel to that line. The StartPoint and EndPoint defaults are (0, 0) and (1, 1), which defines a gradient from the upper-left to the lower-right corners of the target object.

LinearGradientBrush also has a property named GradientStops that is a collection of GradientStop objects. Each GradientStop indicates an Offset relative to the gradient line and a Color at that offset. Generally the offsets range from 0 to 1, but for special purposes they can go beyond the range encompassed by the brush. LinearGradientBrush defines additional properties to indicate how the gradient is calculated and what happens beyond the smallest Offset and the largest Offset.

Here’s the result:

![](img/6954614f8f991964a7238f0df4510617_43_0.png)

If you now consider defining these same brushes in XAML, all of a sudden the limitations of markup become all too evident. XAML lets you define a SolidColorBrush by just specifying the color, but how on earth do you set a Foreground or Background property to a text string defining two points and two or more offsets and colors?

## Property Element Syntax

Fortunately, there is a way. As you've seen, you normally indicate that you want a SolidColorBrush in XAML simply by specifying the color of the brush:

```
<TextBlock Text="Hello, Windows 8!"
       Foreground="Blue"
       FontSize="96" />
```

The SolidColorBrush is created for you behind the scenes.

However, it's possible to use a variation of this syntax that gives you the option of being more explicit about the nature of this brush. Remove that Foreground property, and separate the TextBlock element into start and end tags:

```
<TextBlock Text="Hello, Windows 8!"
       FontSize="96">
</TextBlock>
```

Within those tags, insert additional start and end tags consisting of the element name, a period, and a property name:

```
<TextBlock Text="Hello, Windows 8!"
       FontSize="96">
    <TextBlock.Foreground>
    </TextBlock.Foreground>
</TextBlock>
```

And within those tags put the object you want to set to that property:

```
<TextBlock Text="Hello, Windows 8!"
       FontSize="96">
    <TextBlock.Foreground>
        <SolidColorBrush Color="Blue" />
    </TextBlock.Foreground>
</TextBlock>
```

Now it's explicit that Foreground is being set to an instance of a SolidColorBrush.

This is called property-element syntax, and it's an important feature of XAML. At first it might seem to you (as it did to me) that this syntax is an extension or aberration of standard XML, but it's definitely not. Periods are perfectly valid characters in XML element names.

With that last little snippet of XAML it is now possible to categorize three types of XAML syntax:

- The TextBlock and SolidColorBrush are both examples of “object elements” because they are XML elements that result in the creation of objects.
- The Text, FontSize, and Color settings are examples of “property attributes.” They are XML attributes that specify the settings of properties.
- The TextBlock.Foreground tag is a “property element.” It is a property expressed as an XML element.

XAML poses a restriction on property element tags: Nothing else can go in the start tag. The object being set to the property must be content that goes between the start and end tags.

The following example uses a second set of property element tags for the Color property of the SolidColorBrush:

```
<TextBlock Text="Hello, Windows 8!"
      FontSize="96">
  <TextBlock.Foreground>
    <SolidColorBrush>
      <SolidColorBrush.Color>
        Blue
      </SolidColorBrush.Color>
    </SolidColorBrush>
  </TextBlock.Foreground>
</TextBlock>
```

If you want, you can set the other two properties of the TextBlock similarly:

```
<TextBlock>
  <TextBlock.Text>
    Hello, Windows 8
  </TextBlock.Text>
  <TextBlock.FontSize>
    96
  </TextBlock.FontSize>
  <TextBlock.Foreground>
    <SolidColorBrush>
      <SolidColorBrush.Color>
        Blue
      </SolidColorBrush.Color>
    </SolidColorBrush>
  </TextBlock.Foreground>
</TextBlock>
```

But there’s really no point. For these simple properties, the property attribute syntax is shorter and clearer. Where property-element syntax comes to the rescue is in expressing more complex objects like LinearGradientBrush. Let’s begin again with the property-element tags:

```
<TextBlock Text="Hello, Windows 8!"
      FontSize="96">
  <TextBlock.Foreground>
  </TextBlock.Foreground>
</TextBlock>
```

Put a LinearGradientBrush in there, separated into start tags and end tags. Set the StartPoint and EndPoint properties in this start tag:

```xml
<TextBlock Text="Hello, Windows 8!"
    FontSize="96">
    <TextBlock.Foreground>
        <LinearGradientBrush StartPoint="0 0" EndPoint="1 0">
        </LinearGradientBrush>
    </TextBlock.Foreground>
</TextBlock>
```

Notice that the two properties of type Point are specified with two numbers separated by a space. You can separate the two numbers with a comma if you choose.

The LinearGradientBrush has a GradientStops property that is a collection of GradientStop objects, so include the GradientStops property with another property element:

```xml
<TextBlock Text="Hello, Windows 8!"
    FontSize="96">
    <TextBlock.Foreground>
        <LinearGradientBrush StartPoint="0 0" EndPoint="1 0">
            <LinearGradientBrush.GradientStops>
            </LinearGradientBrush.GradientStops>
        </LinearGradientBrush>
    </TextBlock.Foreground>
</TextBlock>
```

The GradientStops property is of type GradientStopCollection, so let's add that in as well:

```xml
<TextBlock Text="Hello, Windows 8!"
    FontSize="96">
    <TextBlock.Foreground>
        <LinearGradientBrush StartPoint="0 0" EndPoint="1 0">
            <LinearGradientBrush.GradientStops>
                <GradientStopCollection>
                </GradientStopCollection>
            </LinearGradientBrush.GradientStops>
        </LinearGradientBrush>
    </TextBlock.Foreground>
</TextBlock>
```

Finally, add the two GradientStop objects to the collection:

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

And there we have it: a rather complex object expressed entirely in markup.

## Content Properties

The syntax I've just shown you for instantiating and initializing the LinearGradientBrush is actually a bit more extravagant than what you actually need. You might be persuaded of this fact when you consider that all the XAML files we've seen so far have apparently been missing some properties and elements. Look at this little snippet of markup:

```xml
<Page ... >
    <Grid ... >
        <TextBlock ... />
        <TextBlock ... />
        <TextBlock ... />
    </Grid>
</Page>
```

We know from working with the classes in code that the TextBlock elements are added to the Children collection of the Grid, and the Grid is set to the Content property of the Page. But where are those Children and Content properties in the markup?

Well, you can include them if you want. Here are the Page.Content and Grid.Children property elements as they are allowed to appear in a XAML file:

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

This markup is still missing the UIElementCollection object that is set to the Children property of the Grid. That cannot be explicitly included because only elements with parameterless public constructors can be instantiated in XAML files, and the UIElementCollection class is missing that constructor.

The real question is this: Why aren't the Page.Content and Grid.Children property elements required in the XAML file?
