Player to play the selected media file, you must convert the File object returned by JFileChooser to a URL object. Method toURL of class File returns a URI that points to the file on the system. We then invoke method toURL of class URI to get the file’s URL. The try statement (lines 24–32) creates a URL for the selected file and assigns it to mediaURL. The if statement in lines 34–44 checks that mediaURL is not null and creates the GUI components to play the media.

# 24.7 Wrap-Up

In this chapter, you learned how to build multimedia-rich applications with sound, images, graphics and video. We introduced Java’s multimedia capabilities, including the Java Media Framework API and Java Sound API. You used class ImageIcon to display and manipulate images stored in files, and you learned about the different image formats supported by Java. You used the JNLP fileIOopenService to enable the user of a Java Web Start application to select files from the local file system, then used streams to load the contents of those files for use in your programs. You created an animation by displaying a series of images in a specific order. You used image maps to make an application more interactive. You learned how to load audio clips and how to play them either once or in a continuous loop. The chapter concluded with a demonstration of loading and playing video. In the next chapter, you’ll continue your study of GUI concepts, building on the techniques you learned in Chapter 14.

# 24.8 Web Resources

+   www.nasa.gov/multimedia/index.html
+   The NASA Multimedia Gallery contains a wide variety of images, audio clips and video clips that you can download and use to test your Java multimedia programs.
+   commons.wikimedia.org/wiki/Main_Page
+   The Wikimedia Commons site provides access to millions of media files.
+   www.abkg.gov.au/gardens/index.html
+   The Australian National Botanic Gardens website provides links to the sounds of many animals. Try, for example, the Common Bird link under the “Animals in the Gardens” section.
+   www.thefreesite.com
+   This site has links to free sounds and clip art.
+   www.soundcentral.com
+   SoundCentral provides audio clips in WAV, AU, AIFF and MIDI formats.
+   www.animationfactory.com
+   The Animation Factory provides thousands of free GIF animations for personal use.
+   www.clipart.com
+   This site is a subscription-based service for images and sounds.
+   java.sun.com/developer/techDocs/high/repository/
+   The Java look-and-feel Graphics Repository provides images designed for use in a Swing GUI, including toolbar button images.
+   www.freebyte.com/graphicprograms/
+   This guide contains links to several free graphics software programs. The software can be used to modify images and draw graphics.
+   graphicssoft.about.com/od/pixelbasedfreewin/
+   This site provides links to free graphics programs designed for use on Windows machines.