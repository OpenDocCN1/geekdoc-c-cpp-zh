This statement runs the **Shuffle** method in the Python object. The DLR marshals the **data** array into a Python collection and then invokes the **Shuffle** method. When the method completes, the DLR unmarshals the shuffled collection back into the **data** array.

+   11. Build the application and correct any errors.

# Task 4: Test the Python code

+   1. Run the application.
+   
+   2. In the Dynamic Language Interop Tests window, on the **Python Test** tab, in the **Data** box, type some random words that are separated by spaces.
+   
+   3. Click the **Text** option button, and then click **Shuffle**. Verify that the shuffled version of the data appears in the **Shuffled Data** box.
+   
+   4. Click **Shuffle** again. The data should be shuffled again and appear in a different sequence.
+   
+   5. Replace the text in the **Data** box with integer values, click **Integer**, and then click **Shuffle**. Verify that the numeric data is shuffled.
+   
+   6. Close the Dynamic Language Interop Tests window, and then return to Visual Studio.

# Task 5: Create a Ruby object and call Ruby methods

+   1. Examine the **Ruby Test** tab in the InteropTestWindow.xaml file.
+   
+      The **Ruby Test** tab enables you to specify the dimensions of a trapezoid (the angle of the first vertex, the length of the base, the length of the top, and the height) by using a series of slider controls. When you click the **Visualize** button, the application will create an instance of the Ruby **Trapezoid** class and display a graphical representation in the canvas in the lower part of the window. The dimensions and area of the trapezoid will be displayed in the text block that is to the right.
+   
+      The functionality to create the Ruby object and calculate its area and dimensions has not yet been implemented; you will do this in this task.
+   
+   2. Add references to the assemblies listed in the following table. The DLR uses these assemblies to provide access to the IronRuby runtime.