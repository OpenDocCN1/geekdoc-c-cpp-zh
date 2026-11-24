```
this.FontStyle = FontStyle.Italic;
this.Foreground = new SolidColorBrush(Colors.Yellow);

TextBlock txtblk = new TextBlock();
txtblk.Text = "Hello, Windows 8!";
txtblk.HorizontalAlignment = HorizontalAlignment.Center;
txtblk.VerticalAlignment = VerticalAlignment.Center;

contentGrid.Children.Add(txtblk);
}
```

C# doesn't require the `this` prefix to access properties and methods of the class, but when you're editing the files in Visual Studio, typing the `this` prefix invokes Intellisense to give you a list of available methods, properties, and events.

# Images in Code

Judging solely from the XAML files in the HelloImage and HelloLocalImage projects, you might have assumed that the Source property of Image is defined as a string or perhaps the Uri type. In XAML, that Source string is a shortcut for an object of type ImageSource, which encapsulates the actual image that the Image element is responsible for displaying. ImageSource doesn't define anything on its own and cannot be instantiated, but several important classes descend from ImageSource, as shown in this partial class hierarchy:

+   Object
+   DependencyObject
+   ImageSource
+   BitmapSource
+   BitmapImage
+   WriteableBitmap

ImageSource is defined in the Windows.UI.Xaml.Media namespace, but the descendent classes are in Windows.UI.Xaml.Media.Imaging. A BitmapSource can't be instantiated either, but it defines public PixelWidth and PixelHeight properties as well as a SetSource method that lets you read in bitmap data from a file or network stream. BitmapImage inherits these members and also defines a UriSource property.

You can use BitmapImage for displaying a bitmap from code. Besides defining this UriSource property, BitmapImage also defines a constructor that accepts a Uri object. In the HelloImageCode project, the Grid has been given a name of "contentGrid" and a using directive for Windows.UI.Xaml.Media.Imaging has been added to the code-behind file. Here's the BlankPage constructor:

```
Project: HelloImageCode | File: BlankPage.xaml.cs (excerpt)
public BlankPage()
{
```