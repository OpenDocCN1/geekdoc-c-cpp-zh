
the system resources it needs to play the media. Depending on the file, realizing can be a resource-consuming and time-consuming process. Method createRealizedPlayer throws three checked exceptions, NoPlayerException, CannotRealizeException and IOException. A NoPlayerException indicates that the system could not find a player that can play the file format. A CannotRealizeException indicates that the system could not properly identify the resources a media file needs. An IOException indicates that there was an error while reading the file. These exceptions are handled in the catch block in lines 39-50.

Line 28 invokes method getVisualComponent of Player to get a Component that displays the visual (generally video) aspect of the media file. Line 29 invokes method getControlPanelComponent of Player to get a Component that provides playback and media controls. These components are assigned to local variables video and controls, respectively. The if statements in lines 31-32 and lines 34-35 add the video and the controls if they exist. The video Component is added to the CENTER region (line 32), so it fills any available space on the JPanel. The controls Component, which is added to the SOUTH region, typically provides the following controls:

- 1. A positioning slider to jump to certain points in the media clip
- 2. A pause button
- 3. A volume button that provides volume control by right clicking and a mute function by left clicking
- 4. A media properties button that provides detailed media information by left clicking and frame-rate control by right clicking

Line 37 calls Player method start to begin playing the media file. Lines 39-50 handle the various exceptions that createRealizedPlayer throws. The application in Fig. 24.10 displays a JFileChooser dialog for the user to choose a media file. It then creates MediaPanel that plays the selected file and creates a JFrame to display the MediaPanel.

```java
// Fig. 24.10: MediaTest.java
// Test application that creates a MediaPanel from a user-selected file.
import java.io.File;
import java.net.MalformedURLException;
import java.net.URL;
import javax.swing.JFileChooser;
import javax.swing.JFrame;
import javax.swing.*;
public class MediaTest
{
   // launch the application
   public static void main( String args[] )
   {
      // create a file chooser
      JFileChooser fileChooser = new JFileChooser();
      // show open file dialog
      int result = fileChooser.showOpenDialog( null );

      if ( result == JFileChooser.APPROVE_OPTION ) // user chose a file
      {
         URL mediaURL = null;

         try
         {
            // get the file as URL
            mediaURL = fileChooser.getSelectedFile().toURI().toURL();
         } // end try
         catch ( MalformedURLException malformedURLException )
         {
            System.err.println( "Could not create URL for the file" );
         } // end catch

         // if mediaURL != null ) // only display if there is a valid URL
         if ( mediaURL != null )
         {
            JFrame mediaTest = new JFrame( "Media Tester" );
            mediaTest.setDefaultCloseOperation( JFrame.EXIT_ON_CLOSE );

            MediaPanel mediaPanel = new MediaPanel( mediaURL );
            mediaTest.add( mediaPanel );

            mediaTest.setSize( 300, 300 );
            mediaTest.setVisible( true );
         } // end inner if
      } // end outer if
   } // end class MediaTest
}
```

![](img/7bdfb16b216e105fe58410de9f72b932_1028_0.png)

Fig. 24.10 | Test application that creates a MediaPanel from a user-selected file. (Part 2 of 2.)

Method main (lines 12–46) assigns a new JFileChooser to local variable fileChooser (line 15), shows an open file dialog (line 18) and assigns the return value to result. Line 20 checks result to determine whether the user chose a file. To create a Player to play the selected media file, you must convert the File object returned by JFileChooser to a URL object. Method toURL of class File returns a URI that points to the file on the system. We then invoke method toURL of class URI to get the file’s URL. The try statement (lines 24–32) creates a URL for the selected file and assigns it to mediaURL. The if statement in lines 34–44 checks that mediaURL is not null and creates the GUI components to play the media.

## 24.7 Wrap-Up

In this chapter, you learned how to build multimedia-rich applications with sound, images, graphics and video. We introduced Java’s multimedia capabilities, including the Java Media Framework API and Java Sound API. You used class ImageIcon to display and manipulate images stored in files, and you learned about the different image formats supported by Java. You used the JNLP FileOpenService to enable the user of a Java Web Start application to select files from the local file system, then used streams to load the contents of those files for use in your programs. You created an animation by displaying a series of images in a specific order. You used image maps to make an application more interactive. You learned how to load audio clips and how to play them either once or in a continuous loop. The chapter concluded with a demonstration of loading and playing video. In the next chapter, you’ll continue your study of GUI concepts, building on the techniques you learned in Chapter 14.

## 24.8 Web Resources

- www.nasa.gov/multimedia/index.html
- The NASA Multimedia Gallery contains a wide variety of images, audio clips and video clips that you can download and use to test your Java multimedia programs.
- commons.wikimedia.org/wiki/Main_Page
- The Wikimedia Commons site provides access to millions of media files.
- www.abkg.gov.au/gardens/index.html
- The Australian National Botanic Gardens website provides links to the sounds of many animals. Try, for example, the Common Bird link under the “Animals in the Gardens” section.
- www.thefreesite.com
- This site has links to free sounds and clip art.
- www.soundcentral.com
- SoundCentral provides audio clips in WAV, AU, AIFF and MIDI formats.
- www.animationfactory.com
- The Animation Factory provides thousands of free GIF animations for personal use.
- www.clipart.com
- This site is a subscription-based service for images and sounds.
- java.sun.com/developer/techDocs/high/repository/
- The Java look-and-feel Graphics Repository provides images designed for use in a Swing GUI, including toolbar button images.
- www.freebyte.com/graphicprograms/
- This guide contains links to several free graphics software programs. The software can be used to modify images and draw graphics.
- graphicssoft.about.com/od/pixelbasedfreewin/
- This site provides links to free graphics programs designed for use on Windows machines.

## Java Multimedia API References

- www.oracle.com/technetwork/java/javase/tech/media-141984.html
- The online home of the Java Media APIs.
- www.oracle.com/technetwork/java/javafx/index-139508.html
- The Java Sound API home page. Java Sound provides capabilities for playing and recording audio.
- java3d.dev.java.net
- The Java 3D API home page. This API can be used to produce three-dimensional images typical of today's video games.
- java.sun.com/products/java-media/speech/
- The Java Speech API enables programs to perform speech synthesis and speech recognition.
- freetts.sourceforge.net/docs/index.php
- FreeTTS is an implementation of the Java Speech API.

## Summary

## Section 24.2 Loading, Displaying and Scaling Images

- Class ImageIcon's constructors can receive arguments of several different formats, including a byte array containing the bytes of an image; an Image (package java.awt) already loaded in memory; or a String or a URL representing the image's location.
- Java supports several image formats, including Graphics Interchange Format (GIF), Joint Photographic Experts Group (JPEG) and Portable Network Graphics (PNG). The file names for these types typically end with .gif, .jpg (or .jpeg) and .png, respectively.
- Java Web Start programs can access the local file system via the JNLP APIs (package javax.jnlp). You can use JNLP's FileOpenService (p. 969) to request limited access to the local file system.
- The JNLP ServiceManager class's static lookup (p. 972) method obtains a reference to the FileOpenService (p. 969). Since other services are provided by JNLP, this method returns an Object reference, which you must cast to the appropriate type.
- FileOpenService method openFileDialog method (p. 972) displays a file-selection dialog. Java Web Start prompts the user to approve the program's request local file system access. If the user gives permission, the Open dialog is displayed. The openFileDialog method has two parameters—a String to suggest a directory to open and a String array of acceptable file extensions.
- Method openFileDialog returns a FileContents object, which for security reasons does not give the program access to the file's exact location on disk. Instead, the program can get an InputStream and read the file's bytes.
- FileContents method getLength (p. 973) returns the number of bytes in the file.
- Component methods getWidth and getHeight (p. 973) return the width and height of a Component.
- ImageIcon methods getIconWidth and getIconHeight (p. 973) return the width and height of an image, respectively.
- Class Graphics provides overloaded drawImage methods (p. 973), one of which displays a scaled version of an Image (p. 969). The first argument is the image to draw. The second and third arguments represent the upper-left corner coordinates of the Image. The fourth and fifth arguments specify the Image's scaled width and height, respectively. The last argument is a reference to an ImageObserver (p. 973)—an interface implemented by class Component.
- As an Image loads, its ImageObserver receives notifications and updates the image on the screen as necessary.
