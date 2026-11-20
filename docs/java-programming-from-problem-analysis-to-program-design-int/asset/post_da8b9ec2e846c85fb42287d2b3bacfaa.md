

| Member | Description |
|---|---|
| `public void destroy()` | `//Called by the browser or applet viewer. Informs this applet that //it is being reclaimed and that it should destroy any resources //that it has allocated. The method stop is called before destroy.` |
| `public void showStatus(String msg)` | `//Displays the string msg in the status bar.` |
| `public Container getContentPane()` | `//Returns the ContentPane object for this applet.` |
| `public JMenuBar getJMenuBar()` | `//Returns the JMenuBar object for this applet.` |
| `public URL getDocumentBase()` | `//Returns the URL of the document that contains this applet.` |
| `public URL getCodeBase()` | `//Returns the URL of this applet.` |
| `public void update(Graphics g)` | `//Calls the paint() method.` |
| `protected String paramString()` | `//Returns a string representation of this JApplet; mainly used //For debugging.` |

Unlike Java application programs, Java applets do not have the method main. Instead, when a browser runs an applet, the methods init, start, and paint are guaranteed to be invoked in sequence. Therefore, as a programmer, to develop an applet, all you have to do is override one or all of the methods init, start, and paint. Of these three methods, the paint method has one argument, which is a Graphics object. This allows you to use the class Graphics without actually creating a Graphics object. Later in this chapter, when the class Graphics is presented in detail, you will notice that it is an abstract class; therefore, you cannot create an instance of this class. For now, all you need to do is import the package java.awt so that you can use various methods of the class Graphics in the paint method. To do so, you need the following two import statements:

```
import java.awt.Graphics;
import javax.swing.JApplet;
```

Because you create an applet by extending the class JApplet, a Java applet in skeleton form looks something like this:

```
import java.awt.Graphics;
import javax.swing.JApplet;

public class WelcomeApplet extends JApplet
{
}
```

As a general rule, you keep all statements to be executed only once in the init method. The paint method is used to draw various items, including strings, in the content pane of the applet. Thus, in the applets presented in this chapter, we use init to:

- Initialize variables
- Get data from the user
- Place various GUI components

The paint method is used to create the output. The init and paint methods need to share common data items, so these items are the data members of the applet.

Let's now create an applet that will display a welcome message. Because no initialization is required, all you need to do is override the method paint so that it draws the welcome message. Sometimes when you override a method, it is a good idea to invoke the corresponding method of the parent class. Whenever you override the paint method, the first Java statement is:

```
super.paint(g);
```

where g is a Graphics object. Recall that super is a reserved word in Java and refers to the instance of the parent class.

To display the string containing the welcome message, we use the method drawString of the class Graphics. The method drawString is an overloaded method. One of the headings of the method drawString is:

```
public abstract void drawString(String str, int x, int y)
```

The method drawString displays the string specified by str at the horizontal position x pixels away from the upper-left corner of the applet, and the vertical position y pixels away from the upper-left corner of the applet. In other words, the applet has an x-y coordinate system, with x = 0, y = 0 at the upper-left corner; the x value increases from left to right and the y value increases from top to bottom. Thus, the method drawString, as given previously, draws the string str starting at the position (x, y).

The following Java applet displays a welcome message:

```
//Welcome Applet
import java.awt.Graphics;
import javax.swing.JApplet;
public class WelcomeApplet extends JApplet
{
   public void paint(Graphics g)
   {
      super.paint(g); //Line 1
      g.drawString("Welcome to Java Programming", //Line 2
         30, 30);
   }
}
```

In the preceding applet, the statement in Line 1 invokes the paint method of the class JApplet. Notice that the method paint uses a Graphics object as the argument. Recall that the class Graphics is an abstract class, and for this reason, you cannot create an instance of the class Graphics. The system will create a Graphics object for you; you need not be concerned about it. The statement in Line 2 draws the string "Welcome to Java Programming" at the coordinate position (30, 30).

Until now, when we created a GUI application program, we used methods such as setTitle and setSize. As you can see in the preceding applet, such methods are not used in an applet. Note the following about applets:

- The method setTitle is not used in applets because applets do not have titles. An applet is embedded in an HTML document, and the applet itself does not have a title. The HTML document may have a title, which is set by the document.
- The method setSize is not used in applets because the applet's size is determined in the HTML document, not by the applet. You do not need to set the size of the applet.
- You do not need to invoke the method setVisible.
- You do not need to close the applet. When the HTML document containing the applet is closed, the applet is destroyed.
- There is no method main.

As with an application, you compile an applet and produce a .class file. Once the .class file is created, you need to place it in a Web page to run the applet. For example, you can create a file with the .html extension, say, WelcomeApplet.html, with the following lines in the same folder where the WelcomeApplet.class file resides:

```
<HTML>
<HEAD>
<TITLE>WELCOME APPLET</TITLE>
</HEAD>
<BODY>
<OBJECT code = "WelcomeApplet.class" width = "250"
height = "60">
</OBJECT>
</BODY>
</HTML>
```

Once the HTML file is created, you can run your applet either by opening WelcomeApplet.html with a Web browser, or you can enter:

```
appletviewer WelcomeApplet.html
```

at a command-line prompt, if you are using the JDK (Java Development Kit).

Sample Run: Figure 12-2 shows the output of the WelcomeApplet produced by the Applet Viewer in Windows 7 Professional.

![](img/385f0ac1812333f7bf8ea10e955cbe13_828_0.png)

FIGURE 12-2 Output of the WelcomeApplet

You terminate the applet by clicking the close button in the upper-right corner of the Applet Viewer, or by closing the HTML document in which the applet is embedded.

Two ways to make your applets more attractive are to vary the type font and color. Next, we introduce the classes Font and Color, contained in the package java.awt.

## class Font

The GUI programs we have created so far have used only the default font. To show text in different fonts when the program executes, Java provides the class Font. The class Font is contained in the package java.awt, so you need to use the following import statement in your program:

```
import java.awt.*;
```

The class Font contains various constructors, methods, and constants, some of which are described in Table 12-4.

| public Font(String name, int style, int size) | //Constructor //Creates a new Font from the specified name, style, and point //size. |
| --- | --- |
| public String getFamily() | //Returns the family name of this Font. |
| public String getFontName() | //Returns the font face name of this Font. |

Typically, you use only the constructor of the class Font. As shown in Table 12-4, the constructor of the class Font takes the following three arguments:

- A string specifying the font face name (or font name for short)
- An int value specifying the font style
- An int value specifying the font size expressed in points, where 72 points equal one inch

Fonts available on different systems vary widely. However, using the JDK guarantees the following fonts:

- Serif
- SansSerif
- Monospaced
- Dialog
- DialogInput

If you want to know which fonts are available on your system, you can run the program given next. (This program uses a graphics environment, which is covered later in this chapter.)

```
import java.awt.*;

public class FontNames
{
   public static void main(String[] args)
   {
      String[] listOfFontNames =
         GraphicsEnvironment.getLocalGraphicsEnvironment()
            .getAvailableFontFamilyNames();

      for (int i = 0; i < listOfFontNames.length; i++)
         System.out.println(listOfFontNames[i]);
   }
}
```

The class Font contains the constants Font.PLAIN, Font.ITALIC, and Font.BOLD, which you can apply to change the style of a font. For example, the Java statement:

```
new Font("Serif", Font.ITALIC, 12)
```

creates a 12-point Serif italic font. Likewise, the statement:

```
new Font("Dialog", Font.ITALIC + Font.BOLD, 36)
```

creates a 36-point Dialog italic and bold font.

