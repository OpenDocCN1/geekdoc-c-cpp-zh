user. Upon arriving at the page, visitors will be able to potentially access food, exercise, and measurement log entries as well as any uploaded images. In addition to these features, users will also have the ability to leave HTML-based comments providing feedback to other users.

# User Interface

The user interface for this page needs to include areas for the “About Me” text, food, exercise, and measurement log entries, uploaded user images, and visitor comments. Before taking a look at what possible controls should make up the user interface you should try sketching out a few possible layouts to see how best to organize the displayed information. Figure 9-1 shows one potential layout for the public journal user interface. This layout gives plenty of space to the log entries, about text, and comment area while still allowing room for a potential calendar control that can be used to view previous log entries.

![](bbox=[0.09, 0.34, 0.53, 0.68])

FIGURE 9-1

Once you have decided on the layout, figuring out the required controls is not too difficult. For the “About Me” text area, you just use a basic TextBlock. To the right of this text you will display the current image using the same Image control you created on the measurement log page. Below this header information are DataGrid controls for the food, exercise, and measurement log entries. Unlike the DataGrid controls on the various log pages, however, these DataGrid controls need to be read-only so you won’t have any CellEditingTemplate declarations. You should also plan on defaulting these to Collapsed until you have retrieved the public journal settings. Once you have the settings, you can see which data the user has opted to make available and display the appropriate DataGrid.