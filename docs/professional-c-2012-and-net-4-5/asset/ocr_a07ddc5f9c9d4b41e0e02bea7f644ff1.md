```
</Bold>
</Paragraph>
<Paragraph KeepTogether="True">
    <Run>Humpty Dumpty sat on a wall.</Run>
    <LineBreak />
    <Run>Humpty Dumpty had a great fall.</Run>
    <LineBreak />
    <Run>All the King's horses</Run>
    <LineBreak />
    <Run>And all the King's men</Run>
    <LineBreak />
    <Run>Couldn't put Humpty together again.</Run>
</Paragraph>
</FlowDocument>
```

The result is shown in Figure 37-6.

# Lyrics

# Mary had a little lamb

Mary had a little lamb,
little lamb, little lamb,
Mary had a little lamb,
whose fleece was white as snow,
And everywhere that Mary went,
Mary went, Mary went,
and everywhere that Mary went,
the lamb was sure to go.

# Humpty Dumpty

Humpty dumpty sat on a wall
Humpty dumpty had a great fall
All the King's horses
And all the King's men
Couldn't put Humpty together again

FIGURE 37-6

# Lists

The List class is used to create textual unordered or ordered lists. List defines the bullet style of its items by setting the MarkerStyle property. MarkerStyle is of type TextMarkerStyle and can be a number (Decimal), a letter (LowerLatin and UpperLatin), a roman numeral (LowerRoman and UpperRoman), or a graphic (Disc, Circle, Square, Box). List can only contain ListItem elements, which in turn can only contain Block elements.

Defining the following list with XAML results in the output shown in Figure 37-7 (XAML file FlowDocuments/Demo/ListDemo.xaml):

```
<List MarkerStyle="Square">
    <ListItem>
        <Paragraph>Monday</Paragraph>
    </ListItem>
    <ListItem>
        <Paragraph>Tuesday</Paragraph>
    </ListItem>
    <ListItem>
        <Paragraph>Wednesday</Paragraph>
    </ListItem>
</List>
```