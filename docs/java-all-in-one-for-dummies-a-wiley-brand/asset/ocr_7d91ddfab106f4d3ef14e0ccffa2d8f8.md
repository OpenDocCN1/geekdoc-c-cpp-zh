| ImageIcon Constructor and Method | Description |
| :--- | :--- |
| ImageIcon(String filename) | Creates an ImageIcon object from the file indicated by the specified filename. |
| ImageIcon(URL url) | Creates an ImageIcon object from the file indicated by the specified URL. |
| Image getImage() | Gets the Image object associated with this ImageIcon. |
| JLabel and JButton Constructor | Description |
| JLabel(Icon image) | Creates a label with the specified image. (Note that ImageIcon implements the Icon interface.) |
| JButton(Icon image) | Creates a button with the specified image. |
| JButton(String text, Icon image) | Creates a button with the specified text and image. |

# ## Using ImageIcon in a Swing application

In a Swing application, you can load an image directly into an ImageIcon object by specifying the filename in the ImageIcon constructor, like this:

```
ImageIcon pic = new ImageIcon("HalfDome.jpg");
```

Here an ImageIcon object is created from a file named HalfDome.jpg. This file must live in the same directory as the class file. You can just as easily provide a path in the String parameter, however, like this:

```
ImageIcon pic = new ImageIcon("c:\\HalfDome.jpg");
```

Here the file is in the root directory of the C: drive. (Remember that you have to use two backslashes to get a single backslash in a Java string literal.) Then you can attach the image to a Swing component, such as a label or button, to display the image.

Many Swing components can display icons directly, including JLabel, JButton, JCheckBox, and JRadioButton. If you simply want to display the image, use a JLabel component and specify the ImageIcon object in its constructor, like this:

```
JLabel picLabel = new JLabel(pic);
```

Here a label is created from the previously created ImageIcon object named pic. When you add this label to a panel or frame, the image is displayed.