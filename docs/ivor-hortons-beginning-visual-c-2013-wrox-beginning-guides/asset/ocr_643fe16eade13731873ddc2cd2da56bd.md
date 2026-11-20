Pressing Enter with a selection highlighted will create the property. When the value is from a predefined set, IntelliSense will prompt for that too.

You'll use a RichTextBlock element to display the title text, just to introduce this element. This is a powerful element for presenting text, but you'll use it in a simple way. It can display several blocks of text each defined by a Paragraph child element that can have its own font specification and alignment. Make sure the new grid is selected by clicking its XAML element. Click RichTextBlock in the Toolbox pane and then click inside the Grid element. The new element will contain a Paragraph element as a child; if you need more of these you can add them to the XAML manually. Edit the RichTextBlock XAML and its child so that it looks like this:

```
<RichTextBlock FontFamily="Freestyle Script" FontWeight="Bold"
    FontSize="90" TextAlignment="Center" VerticalAlignment="Center" Foreground="Red"
    >
<Paragraph>
<Run Text="Test Your Memory!"/>
</Paragraph>
</RichTextBlock>
```

The FontFamily property value identifies the font. I chose "Freestyle Script" as a fun font for the application title. I also set the FontWeight property to "Bold". The FontSize property value is "90" so you have a sizeable title. The TextAlignment property value is "Center" and the Foreground property value is "Red" so the text will be centered and in red. The VerticalAlignment property value determines how the RichTextBlock element is aligned in its parent. The Runchild element for the Paragraph element defines a block of formatted or unformatted text. You could write the Run element as:

```
<Run>Test Your Memory!</Run>
```

The complete XAML for the title should now look something like:

```
<!-- The title for the game --> -->
<Grid Grid.ColumnSpan="2" Background="Bisque">
<RichTextBlock FontFamily="Freestyle Script" FontWeight="Bold"
    FontSize="90" TextAlignment="Center" Foreground="Red"
    VerticalAlignment="Center">
<Paragraph>
<Run Text="Test Your Memory!"/>
</Paragraph>
</RichTextBlock>
</Grid>
```

I added a comment at the beginning of the block of XAML to identify it. You'll add something to cells (1,0) and (2,0) of the base grid next.

# Adding Game Controls

You will add just two game control buttons. There's space for more if you want to develop the game further. One button will be a Start button to reset the game with a new random deal of the cards and the other will display instructions on how to play the game. You'll add the functionality for these later.