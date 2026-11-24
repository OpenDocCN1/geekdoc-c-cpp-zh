
preview of the page's appearance.

You can also skip all the typing and simply drag a TextBlock from the Visual Studio Toolbox and then set the properties in a table, but I won't be doing that in this book. I'll instead describe the creation of these programs as if you and I actually type in the code and markup just like real programmers.

Press F5 to compile and run this program, or select Start Debugging from the Debug menu. Even for simple programs like this, it's best to run the program under the Visual Studio debugger. If all goes well, this is what you'll see:

![](img/9d61d99743d35bdf4f16b955a5508be2_19_0.png)

The HorizontalAlignment and VerticalAlignment attributes on the TextBlock have caused the text to be centered, obviously without the need for you the programmer to explicitly determine the size of the video display and the size of the rendered text. You can alternatively set HorizontalAlignment to Left or Right, and VerticalAlignment to Top or Bottom to position the TextBlock in one of nine places in the Grid. As you'll see in Chapter 4, "Presentation with Panels," the Windows Runtime provides precise pixel placement of visual objects, but usually you'll want to rely on the built-in layout features.

The TextBlock has Width and Height properties, but generally you don't need to bother setting those. In fact, if you set the Width and Height properties on this particular TextBlock, you might end up cropping part of the text or interfering with the centering of the text on the page. The TextBlock knows better than you how large it should be.

You might be running this program on a device that responds to orientation changes, such as a tablet. If so, you'll notice that the page content dynamically conforms to the change in orientation and aspect ratio, apparently without any interaction from the program. The Grid, the TextBlock, and the Windows 8 layout system are doing most of the work.

To terminate the Hello program, press Shift+F5 in Visual Studio, or select Stop Debugging from the Debug menu. You'll notice that the program hasn't merely been executed, but has actually been deployed to Windows 8 and is now executable from the start screen. The icon is not very pretty, but the program's icons are all stored in the Assets directory of the project so you can spruce them up if you want. You can run the program again outside of the Visual Studio debugger right from the Windows 8 start screen.

## Graphical Greetings

Traditional "hello" programs display a greeting in text, but that's not the only way to do it. The HelloImage project accesses a bitmap from my website using a tiny piece of XAML:

```
Project: HelloImage | File: BlankPage.xaml (excerpt)
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <Image Source="http://www.charlespetzold.com/pwc/PetzoldJersey.jpg" />
</Grid>
```

The Image element is defined in Windows.UI.Xaml.Controls namespace, and it's the standard way to display bitmaps in a Windows Runtime program. By default, the bitmap is stretched to fit the space available for it while respecting the original aspect ratio:

![](img/9d61d99743d35bdf4f16b955a5508be2_20_0.png)

If you make the page smaller—perhaps by changing the orientation or invoking a snap view—the image will change size to accommodate the new size of the page.

You can override the default display of this bitmap by using the Stretch property defined by Image. The default value is the enumeration member Stretch.Uniform. Try setting it to Fill:

```
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <Image Source="http://www.charlespetzold.com/pwc/PetzoldJersey.jpg" Stretch="Fill" />
</Grid>
```

Now the aspect ratio is ignored and the bitmap fills the container:

![](img/9d61d99743d35bdf4f16b955a5508be2_21_0.png)

Set the Stretch property to None to display the image in its pixel dimensions (320 by 400):

![](img/9d61d99743d35bdf4f16b955a5508be2_21_1.png)

You can control where it appears on the page by using the same HorizontalAlignment and VerticalAlignment properties you use with TextBlock.

The fourth option for the Stretch property is UniformToFill, which respects the aspect ratio but fills the container regardless. It achieves this feat by the only way possible: clipping the image. Which part of the image that gets clipped depends on the HorizontalAlignment and VerticalAlignment properties.

Accessing bitmaps over the Internet is dependent on a network connection and even then might require some time. A better guarantee of having an image immediately available is to bind the bitmap into the application itself.

You can create simple bitmaps right in Windows Paint. Let's run Paint and use the File Properties option to set a size of 480 by 320 (for example). Using a mouse, finger, or stylus, you can create your own personalized greeting:

![](img/9d61d99743d35bdf4f16b955a5508be2_22_0.png)

The Windows Runtime supports the popular BMP, JPEG, PNG, and GIF formats, as well as a couple less common formats. For images such as the one above, PNG is common, so save it with a name like Greeting.png.

Now create a new project: HelloLocalImage, for example. It's common to store bitmaps used by a project in a directory named Images. In the Solution Explorer, right-click the project name and choose Add and New Folder. (Or, if the project is selected in the Solution Explorer, pick New Folder from the Project menu.) Give the folder a name such as Images.

Now right-click the Images folder and choose Add and Existing Item. Navigate to the Greeting.png file you saved and click the Add button. Once the file is added to the project, you'll want to right-click the Greeting.png file name and select Properties. In the Properties panel, make sure the Build Action is set to Content. You want this image to become part of the content of the application.

The XAML file that references this image looks very much like one for accessing an image over the web:

```
Project: HelloLocalImage | File: BlankPage.xaml (excerpt)
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <Image Source="Images/Greeting.png"
           Stretch="None" />
</Grid>
```

Notice that the Source property is set to the folder and file name. Here's how it looks:

![](img/9d61d99743d35bdf4f16b955a5508be2_23_0.png)

Sometimes programmers prefer giving a name of Assets to the folder that stores application bitmaps. You'll notice that the standard project already contains an Assets folder containing program icons. You can use that same folder for your other images instead of creating a separate folder.

## Variations in Text

You might be tempted to refer to the Grid, TextBlock, and Image as "controls," perhaps based on the knowledge that these classes are in the Windows.UI.Xaml.Controls namespace. Strictly speaking, however, they are not controls. The Windows Runtime does define a class named Control but these three classes do not descend from Control. Here's a tiny piece of the Windows Runtime class hierarchy showing the classes encountered so far:

- Object
  - DependencyObject
    - UIElement
      - FrameworkElement
        - TextBlock
        - Image
        - Panel

Page derives from Control but TextBlock and Image do not. TextBlock and Image instead derive from UIElement and FrameworkElement. For that reason, TextBlock and Image are more correctly referred to as “elements,” the same word often used to describe items that appear in XAML files.

The distinction between an element and a control is not always obvious. Visually, controls are built from elements, and the visual appearance of the control can be customizable through a template. But the distinction is useful nonetheless. A Grid is also an element, but it’s more often referred to as a “panel,” and that (as you’ll see) is a very useful distinction.

Try this: In the original Hello program move the Foreground attribute and all the font-related attributes from the TextBlock element to the Page. The entire BlankPage.xaml file now looks like this:

```
<Page
x:Class="Hello.BlankPage"
xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
xmlns:local="using:Hello"
xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
mc:Ignorable="d"
FontFamily="Times New Roman"
FontSize="26"
FontStyle="Italic"
Foreground="Yellow">
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
<TextBlock Text="Hello, Windows 8!"
HorizontalAlignment="Center"
VerticalAlignment="Center" />
</Grid>
</Page>
```

You’ll discover that the result is exactly the same. When these attributes are set on the Page element, they apply to everything on that page.

Now try setting the Foreground property of the TextBlock to red:

```
<TextBlock Text="Hello, Windows 8!"
Foreground="Red"
HorizontalAlignment="Center"
VerticalAlignment="Center" />
```

The local red setting overrides the yellow setting on the Page.

The Page, Grid, and TextBlock form what is called a “visual tree” of elements, except that in the XAML file the tree is upside-down. The Page is the trunk of the tree, and its descendants (Grid and
