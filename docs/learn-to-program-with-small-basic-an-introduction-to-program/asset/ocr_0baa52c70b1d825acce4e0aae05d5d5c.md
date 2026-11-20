v2, and v3, rounding each value to the nearest hundredth (lines 11–14). The subroutine then shows the computed values at the correct locations on top of the background image (lines 15–18).

Most of the work in this program was designing the GUI (drawing the background images and positioning the text boxes on top of the background image). Then you had to write the code for handling the events, performing the calculations, and displaying the results. Congratulations; you just made a virtual electrical circuit!

In the next section, you’ll write a GUI program that explains another object in the Small Basic library, the Flickr object.

> **TRY IT OUT 12-3**
> 
> Think of ways to change this simulation to something else. Use different background images, like architectural blueprints, a pizza, or a Google Maps photo of your neighborhood. Then update the placement of the text boxes and the logic/math of what’s entered to match your new theme. Head to http://tiny.cc/sharesimulation/ to show off your program and to see what others created.

# Program Your Own Image Viewer

In this section, you’ll create an image viewer called ImageViewer.sb that displays images from Flickr (a photo-sharing website) based on search input from a user. Small Basic gives you an object, appropriately named Flickr, which gets images from the Flickr website: http://www.flickr.com/. Figure 12-7 shows the GUI for this program.

> **NOTE**
> 
> You’ll need Small Basic version 1.1 or later to use the Flickr object.

![](bbox=[0.24, 0.63, 0.73, 0.83])

Figure 12-7. Sample output of the ImageViewer.sb program

The ImageViewer.sb program includes a text box into which the user enters the search tag and a button (labeled Next). When the user clicks the