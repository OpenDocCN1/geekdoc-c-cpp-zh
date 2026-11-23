# 1.2. Drag and Drop Steps

For example, files, folders, and selections of content are some of the more common objects manipulated through drag-and-drop operations.

+   - Step 1. Detect a drag as a combination of MouseMove and MouseLeftButtonDown events, use PreviewMouseLeftButtonDown event
+   - Step 2. Find the data you want to drag and create a DataObject that contains the format, the data and the allowed effects, such as Data of WPF Controls, File or Folder, HTML...
+   - Step 3. Initiate the dragging by calling DoDragDrop ()
+   - Step 4. Set the AllowDrop property to True on the elements you want to allow dropping:
+   - Step 5. Register a handler to the DragEnter event to detect a dragging over the drop location.
+     - Check the format and the data by calling GetDataPresent () on the event args argument.
+     - If the data can be dropped, set the Effect property on the event args argument to display the appropriate mouse cursor.
+   - Step 6. When the user releases the mouse button the DragDrop event is called.
+     - Get the data by calling the GetData () method on the Data object provided in the event args argument.
+     - Add this data to WPF Controls.

# 2. Data Transfer

Drag-and-drop is part of the more general area of data transfer. Data transfer includes drag-and-drop and copy-and-paste operations.