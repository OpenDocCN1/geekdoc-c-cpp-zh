```
44 setGraphic(vbox); // attach custom layout to ListView cell
45 }
46 }
47 }
```

# Fig. 13.17 | Custom ListView cell factory that displays an image and text.

# Constructor

The constructor (lines 17–29) configures the instance variables we use to build the custom presentation. Line 18 indicates that the VBox’s children should be centered. Lines 20–22 configure the ImageView and attach it to the VBox’s collection of children. Line 20 indicates that the ImageView should preserve the image’s aspect ratio, and line 21 indicates that the ImageView should be 100 points tall. Line 22 attaches the ImageView to the VBox.

Lines 24–26 configure the Label1 and attach it to the VBox’s collection of children. Line 24 indicates that the Label1 should wrap its text if it’s too wide to fit in the Label1’s width, and line 25 indicates that the text should be centered in the Label1. Line 26 attaches the Label1 to the VBox. Finally, line 28 indicates that the cell should use its preferred width, which is determined from the width of its parent ListView.

# Method updateItem

Method updateItem (lines 32–46) configures the Label’s text and the ImageView’s Image then displays the custom presentation in the ListView cell. This method is called by the ListView’s cell factory when a ListView cell is required—that is, when the ListView is first displayed and when ListView cells are about to scroll onto the screen. The method receives the Book to display and a boolean indicating whether the cell that’s about to be created is empty. You must call the superclass’s version of updateItem (line 35) to ensure that the custom cells display correctly.

If the cell is empty or the item parameter is null, then there is no Book to display and line 38 calls the ImageTextCell’s inherited setGraphic method with null. This method receives as its argument the Node that should be displayed in the cell. Any JavaFX Node can be provided, giving you tremendous flexibility for customizing a cell’s appearance.

If there is a Book to display, lines 40–45 configure the ImageTextCell’s Label1 and ImageView. Line 44 configures the Book’s Image and sets it to display in the ImageView. Line 43 sets the Label1’s text to the Book’s title. Finally, line 38 uses method setGraphic to set the ImageTextCell’s VBox as the custom cell’s presentation.

> **Performance Tip 13.1**
> For the best ListView performance, it’s considered best practice to define the custom presentation’s controls as instance variables in the ListCell subclass and configure them in the subclass’s constructor. This minimizes the amount of work required in each call to method updateItem.

# 13.6.4 CoverViewerController Class

Once you’ve defined the custom cell layout, updating the CoverViewerController to use it requires that you set the ListView’s cell factory. Insert the following code as the last statement in the CoverViewerController’s initialize method: