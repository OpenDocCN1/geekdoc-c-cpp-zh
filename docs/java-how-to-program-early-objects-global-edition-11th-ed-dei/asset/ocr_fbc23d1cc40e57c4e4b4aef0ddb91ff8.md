![](bbox=[0.235, 0.115, 0.755, 0.465])

Fig. 13.12 | Cover Viewer with Java How to Program selected.

# ## 13.5.1 Technologies Overview

This app uses a ListView control to display a collection of book titles. Though you can individually add items to a ListView, in this app you’ll bind an ObservableList object to the ListView. If you make changes to an ObservableList, its observer (the ListView in this app) will automatically be notified of those changes. Package javafx.collections defines ObservableList (similar to an ArrayList) and other observable collection interfaces. The package also contains class FXCollections, which provides static methods for creating and manipulating observable collections. You’ll use a property listener to display the correct image when the user selects an item from the ListView—in this case, the property that changes is the selected item.

# ## 13.5.2 Adding Images to the App’s Folder

From this chapter’s examples folder, copy the images folder (which contains the large and small subfolders) into the folder where you’ll save this app’s FXML file, and the source-code files CoverViewer.java and CoverViewerController.java. Though you’ll use only the large images in this example, you’ll copy this app’s folder to create the next example, which uses both sets of images.

# ## 13.5.3 Building the GUI

In this section, we’ll discuss the Cover Viewer app’s GUI. As you’ve done previously, create a new FXML file, then save it as CoverViewer.fxml.