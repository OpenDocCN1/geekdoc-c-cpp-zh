The text that will be displayed is specified by the Text property value. The Foreground property value determines the color for the text. The font size and weight are defined by the FontSize and FontWeight property values. There are other TextBlock properties that define the font characteristics such as FontStyle and FontFamily, but I'll leave you to explore those possibilities.

The complete XAML for the card in cell (0,0) in cardGrid should be like this:

```
```xml
<Grid Grid.Row="0" Grid.Column="0" Background="Azure" Margin="5">
    <Grid Margin="10" Width="50" Height="50">
        <Rectangle Fill="Blue" Stroke="Black" Tapped="Shape_Tapped" />
        <Ellipse Fill="Red" Stroke="Black" Tapped="Shape_Tapped" />
        <Polygon Fill="Green" Points="0,50 50,50 25,0"
            HorizontalAlignment="Center" VerticalAlignment="Center"
            Stroke="Black" Tapped="Shape_Tapped" />
    </Grid>
    <TextBlock Text="Card Back" FontSize="27" Foreground="Black" FontSize="32" FontWeight="Bold"
        VerticalAlignment="Center" HorizontalAlignment="Center"
        Tapped="CardBack_Tapped" />
</Grid>
```
```

Save the file. It's a good idea to save the project files when you make changes. With the UI for one card created, the rest of the cards will be a piece of cake.

# Adding Event Handling

You haven't finished the UI yet so it may seem premature to start talking about event handlers for the cards, but because there are only two, and these will be the same for every card, you might as well add them now. You will want to respond to tapped events from each of the shape elements and the TextBlock element that represents the card back. You won't respond to events on the Grid elements in the cardGrid cells, so they are essentially inert.

Let's start with the square on a card. In the XAML for the Rectangle element, right-click the value of the Tapped property and select Go To Definition from the context menu. Alternatively, just press F12 with the cursor in the Tapped property value. The MainPage.xaml.cpp file contents will be displayed and you'll see that an implementation for the Shape_Tapped() handler has been added. Return to the XAML and repeat the process for the property value for the Tapped handler in the TextBlock element. You have added all the handlers you need for the cards and you'll add the code for these later. Easy, wasn't it?

It would be nice to highlight the card that is touched or is under the mouse cursor when the game is played. One way to do this is to implement handlers for the PointerEntered and PointerExited events for the Grid element that defines the background color for a card as azure. You'll be able to implement these handlers so the background color changes as the cursor enters and exits the area occupied by the element. You can do this via the Properties pane, just for the experience.

Click the Grid element with the azure color and display the Properties pane for it. Display the event handlers for the element by clicking the rightmost button at the top of the Properties pane (there's a tooltip displayed when you hover the cursor over the button). Enter Card_Entered