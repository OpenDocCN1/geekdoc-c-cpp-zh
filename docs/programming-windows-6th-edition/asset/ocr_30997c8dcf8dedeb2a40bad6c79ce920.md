the Path provides the name of the property.

When I'm typing a Binding markup extension, I always want to put quotation marks around the property values, but that's wrong. Quotation marks do not appear in a binding expression.

The final TextBlock shows the Binding expressed in less common property-element syntax:

```
<TextBlock.Foreground>
    <Binding ElementName="topTextBlock" Path="Foreground" />
</TextBlock.Foreground>
```

With this syntax, the quotation marks around the element name and path are required.

You can also create a Binding object in code and set it on a target property by using the SetBinding method defined by FrameworkElement. When doing this, you'll discover that the binding target must be a dependency property.

The Path property of the Binding class is called Path because it can actually be several property names separated by periods. For example, replace one of the Text settings in this project with the following:

```
Text="{Binding ElementName=topTextBlock, Path=FontFamily.Source}"
```

The first part of the Path indicates that we want something from the FontFamily property. That property is set to an object of type FontFamily, which has a property named Source indicating the font family name. The text displayed by this TextBlock is therefore "Times New Roman."

Try this on any TextBlock in this project:

```
Text="{Binding RelativeSource={RelativeSource Self}, Path=FontSize}"
```

That's a RelativeSource markup extension inside a Binding markup extension, and you use it to reference a property of the same element on which the binding is set.

With StaticResource, Binding, and RelativeSource, you've now seen 60 percent of the XAML markup extensions supported by the Windows Runtime. The TemplateBinding markup extension won't turn up until a later chapter.

The remaining markup extension is not used very often, but when you need it, it's indispensable. Suppose you've defined an implicit style for the Grid that includes a Background property, and it does exactly what you want except for one Grid where you want the Background property to be its default value of null. How do you specify null in markup? Like so:

```
Background="{x:Null}"
```

Or suppose you've defined an implicit style and there's one element where you don't want any part of the style to apply. Inhibit the implicit style like so:

```
Style="{x:Null}"
```

You have now seen nearly all the elements and attributes that appear with an "x" prefix in Windows