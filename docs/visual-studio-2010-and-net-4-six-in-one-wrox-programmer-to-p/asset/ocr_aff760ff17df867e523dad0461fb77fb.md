Image category in the Properties window, as shown in Figure 16-5.

# Image URL Rendering

By default, the RenderType property of a Chart control is set to ImageTag (as Figure 16-5 shows). The ImageLocation and ImageStorageMode properties determine how images are stored and retrieved when the HTML page is about to display them. ImageStorageMode is set to UseHttpHandler by default, but you can change it to UseImageLocation to specify a folder where the generated chart images should be put.

You can also define the type of image used for the chart picture by setting up the ImageType property to one of the Bmp, Jpeg, Png (this is the default), or Emf values. When you select the Jpeg format, you can also set the Compression property to a value between 0 and 100, where 0 provides the best picture quality and 100 the worst.

# Changing Image Location

When you render a chart picture as an image, it is automatically saved to a file. The ImageLocation property determines the absolute or relative location and name of this file, and the file extension is automatically added, depending on the image type specified.

Open the SimpleAspNetChart project again to play with the image rendering options. Create a new folder under the project root in Solution Explorer and name it ChartImages. Change the ImageStorageMode property to UseImageLocation. This will cause the image to be stored in a well-defined folder on the web server. Set the ImageLocation property to /ChartImages/ ChartPic_SEQ(4,3). This value tells the chart control the location of where the rendered chart picture files should be stored. The #SEQ(4,3) formatter instructs the chart to create a sequential number as the part of the chart picture filename, where 4 is the maximum sequential number and 3 is the image file time to live (in seconds).

Start the application by pressing Ctrl+F5 and click the “Draw the Chart!” button three times with different input parameters. Without closing the application, go back to Visual Studio. In the Solution Explorer, right-click on the ChartImages folder and then click the Open Folder command in Windows Explorer. You can see all chart images rendered since the application was launched, as shown in Figure 16-6.

You can recognize the four chart pictures already rendered. The first holds only a chart title. Now, click the “Draw the Chart!” button again with a new set of parameters and look back to the ChartImages folder. It still has four image files, but the first picture was overridden with the file representing the last chart — as a result of 4 in #SEQ(4,3). You can see the folder content in Figure 16-7.

![](bbox=[0.56, 0.1, 0.88, 0.33])

FIGURE 16-5: Chart properties for image handling