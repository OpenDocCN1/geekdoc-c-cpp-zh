```
// Fig. 24.5: LogoAnimator.java
// Displaying animated images on a JFrame.
import javax.swing.JFrame;

public class LogoAnimator
{
   // execute animation in a JFrame
   public static void main( String args[] )
   {
      LogoAnimatorPanel animation = new LogoAnimatorPanel();

      JFrame window = new JFrame( "Animator test" ); // set up window
      window.setDefaultCloseOperation( JFrame.EXIT_ON_CLOSE );
      window.add( animation ); // add panel to frame

      window.pack(); // make window just large enough for its GUI
      window.setVisible( true ); // display window

      animation.startAnimation(); // begin animation
   } // end main
} // end class LogoAnimator
```

![](bbox=[0.13, 0.45, 0.86, 0.55])

Fig. 24.5 | Displaying animated images on a JFrame.

# Class LogoAnimatorPanel1

Class LogoAnimatorPanel1 (Fig. 24.4) maintains an array of ImageIcons (declared at line 16) that are loaded in the constructor (lines 25–61). The constructor begins by using the JNLP FileIOpenService’s openMultiFileDialog method to display a file-selection dialog that allows the user to select multiple files at once. We named our sample images such that they all have the same base name (“deitel”) followed by a two-digit number from 00–29. This ensures that our images are in the proper order for the animation. As in this chapter’s first example, first the user is prompted to give permission, then the Open dialog appears if permission is granted. FileIOpenService method openMultiFileDialog takes the same arguments as method openFileDialog but returns an array of FileContent objects representing the set of files selected by the user. When you run this application, navigate to a folder containing the images you wish to use and select the images. If you wish, you can use the 30 images we provide in this example’s subdirectory named images.

Line 39 creates the array of ImageIcons, then lines 42–51 populate the array by creating a byte array (lines 45–46) for the current image’s data, reading the bytes of the image into the array (line 49) and creating an ImageIcon object from the byte array. Lines 54–55 determine the width and height of the animation from the size of the first image in array images—we assume that all the images have the same width and height.