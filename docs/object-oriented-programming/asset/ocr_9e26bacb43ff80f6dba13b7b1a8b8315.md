You use the methods described in Table 22, whenever, you want to add new functionality, such as, showing a message in the status window, playing an audio clip in an applet. Now, you will create an applet. The following are the steps to create an applet:

+   1. To create an applet first import two packages (java.applet.* and java.awt.*) and then extend the Applet class. The following code snippet declares an applet named HelloApplet:
+   
+   ```java
+   import java.applet.*;
+   import java.awt.*;
+   public class HelloApplet extends Applet { ... }
+   ```

+   2. Invoke the paint() method by passing an object of the Graphics class in the HelloApplet applet, as shown in the following code snippet:
+   
+   ```java
+   import java.applet.Applet;
+   import java.awt.*;
+   public class HelloApplet extends Applet {
+   public void paint(Graphics g) { }
+   }
+   ```

+   3. Invoke the drawString() method in the body of the paint() method to display a message in an applet, as shown in the following code snippet:
+   
+   ```java
+   import java.applet.Applet;
+   import java.awt.*;
+   public class HelloApplet extends Applet {
+   public void paint(Graphics g) {
+   g.drawString("Hello from Java!", 60, 100);
+   }
+   }
+   ```

+   4. Save the file as HelloApplet.java in D:\\codes\\Appendix A location and compile it by using the javac command from the command prompt. The following command line shows how to compile the HelloApplet applet from the command prompt:
+   
+   ```
+   D:\\code\\Appendix A>javac HelloApplet.java
+   ```
+   
+   After compiling the HelloApplet.java file, you get the HelloApplet.class file in the same location (D:\\code\\Appendix A).

+   5. Creates an HTML file named HelloApplet.html (in D:\\code\\Appendix A location) and write the code provided in following code snippet:
+   
+   ```html
+   <APPLET
+   CODE=HelloApplet.class
+   WIDTH=300
+   HEIGHT=200 >
+   </APPLET>
+   ```

In the preceding codes snippet, the <applet> tag loads the HelloApplet applet in a window whose width is 300 point, and height is 200 point.