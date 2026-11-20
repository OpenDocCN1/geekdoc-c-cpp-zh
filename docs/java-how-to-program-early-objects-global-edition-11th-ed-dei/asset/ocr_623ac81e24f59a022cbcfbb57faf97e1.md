# fx:id Property Values for This App's Controls

Figure 13.13 shows the fx:id properties of the Cover Viewer app's programmatically manipulated controls. As you build the GUI, you should set the corresponding fx:id properties in the FXML document.

![](bbox=[0.22, 0.2, 0.78, 0.65])

Fig. 13.13 | Cover Viewer app's programmatically manipulated controls labeled with their fx:ids.

# Adding and Configuring the Controls

Using the techniques you learned previously, create a BorderPane. In the left area, place a ListView control, and in the center area, place an ImageView control.

For the ListView, set the following properties:

+   - Margin—8 (for the right margin) to separate the ListView from the ImageView
+   - Pref Width—200
+   - Max Height—MAX_VALUE
+   - Min Width, Min Height, Pref Height and Max Width—USE_COMPUTED_SIZE

For the ImageView, set the Fit Width and Fit Height properties to 370 and 480, respectively. To size the BorderPane based on its contents, set its Pref Width and Pref Height to USE_COMPUTED_SIZE. Also, set the Padding property to 8 to inset the BorderPane from the stage.