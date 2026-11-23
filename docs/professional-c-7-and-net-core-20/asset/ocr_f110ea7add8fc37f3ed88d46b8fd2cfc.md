elements are TextElements and represent a text. A Block element allows you to define a paragraph. The Paragraph class derives from Block. Blocks can contain Inline elements.

![](bbox=[0.09, 0.14, 0.8, 0.45])

FIGURE 36-13

Let's have a look at the following TextBlock element containing Bold, LineBreak, Hyperlink, Italic, Underline, Run, and Span elements (code file TextSample/MainPage.xaml):

```
<TextBlock Margin="112" x:Name="text1" IsTextSelectionEnabled="True"
SelectionBrush="Green" FontFamily="Segoe UI" Foreground="Black"
Bold:This is bold.
<Hyperlink NavigateUri="http://christiannagel.com">
CP Blog /Hyperlink><LineBreak />
<Italic>This is italic.</Italic><LineBreak />
<Underline>This is underlined.</Underline><LineBreak />
<Run FontSize="24">Run</Run>
<Span FontFamily="Calibri">
<Run FontSize="24">Span can contain inlines./Run>
<Italic>Italic is a span,as can be.</Italic>
<Underline>True</Underline><Underline>Underline can contain inlines as well
</Span>
</TextBlock>
```

All the elements defined as the children of the TextBlock are added to the Inlines property. The class TextBlock defines the property Inlines as a ContentProperty, much as the ButtonBase class defines the property Content as a ContentProperty.

The classes LineBreak, Run, and Span derive from Inline and can be used in an Inline collection. The Run class defines a Text property that you can fill with text content, and you set font information with properties of the Run element. The Span element itself can be a container for further inline elements. Bold, Italic, and Hyperlink derive from Span; thus, they can be used as Inline elements as well, and they can contain other Inline elements.

Figure 36-14 shows the TextBlock element that contains all those Inline elements.