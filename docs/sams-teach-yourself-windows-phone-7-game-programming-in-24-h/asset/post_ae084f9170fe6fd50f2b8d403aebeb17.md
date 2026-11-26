

camera, microphone input, and various phone-type features (like accessing an address book and dialing).

![](img/d41fcfb94f02022f7416ccf67661ae3f_41_0.png)

FIGURE 2.5 Making quick changes to the page is easy with Expression Blend.

To find out whether your preferred web browser supports Silverlight, visit the installer web page at http://www.microsoft.com/getsilverlight/get-started/install.

The Visual Studio 2010 project templates specific to Silverlight are highlighted in bold in the list below. These are the same project templates shown in Expression Blend!

- Windows Phone Application (Visual C#)
- Windows Phone Databound Application (Visual C#)
- Windows Phone Class Library (Visual C#)
- Windows Phone Panorama Application (Visual C#)
- Windows Phone Pivot Application (Visual C#)
- Windows Phone Game (4.0) (Visual C#)
- Windows Phone Game Library (4.0) (Visual C#)
- Windows Game (4.0) (Visual C#)
- Windows Game Library (4.0) (Visual C#)
- Xbox 360 Game (4.0) (Visual C#)
- Xbox 360 Game Library (4.0) (Visual C#)
- Content Pipeline Extension Library (4.0)
- Empty Content Project (4.0) (Visual C#)

Let's create a quick project in Visual Studio in order to compare it with Expression Blend. You'll note right away that it is not the same rich design environment, but is more programmer oriented.

## Try It Yourself

## Comparing Visual Studio with Expression Blend

Let's create a new project in Visual C# 2010 in order to compare it with Expression Blend. Follow these steps:

- 1. Open the New Project dialog with File, New Project.
- 2. Next, in the New Project dialog, choose the target folder for the project and type in a project name, as shown in Figure 2.6.

FIGURE 2.6 Creating a new Silverlight project in Visual C# 2010 Express.

![](img/d41fcfb94f02022f7416ccf67661ae3f_42_0.png)

- 3. Click the OK button to generate the new project shown in the figure. Not very user-friendly, is it? First of all, double-clicking a label does not make it editable, among other limitations (compared to Expression Blend). Where are the control properties? Oh, yes, in the Properties window in Visual Studio. See Figure 2.7. This is also very data-centric, which programmers love and designers loathe. The view on the left is how the page appears on the device (or emulator); the view on the right is the HTML-like source code behind the page, which can be edited.

- 4. Bring up the Properties window (if not already visible) by using the View menu. Select a control on the page, such as the application title. Scroll down in the Properties to the Text property, where you can change the label's text, as shown in Figure 2.8. Play around with the various properties to change the horizontal alignment, the color of the text, and so on. Open the Toolbox (located on the left side of Visual Studio) to gain access to new controls such as the Ellipse control shown here.

![](img/d41fcfb94f02022f7416ccf67661ae3f_43_0.png)

FIGURE 2.7 The new Silverlight project has been created.

![](img/d41fcfb94f02022f7416ccf67661ae3f_43_1.png)

FIGURE 2.8 Adding content to the Silverlight page.

## XNA Game Studio

XNA Game Studio 4.0 was released in the fall of 2010. (From now on, let's just shorten this to "XNA" or "XNA 4.0", even though "Game Studio" is the name of the SDK, and "XNA" is the overall product name.) XNA 4.0 saw several new improvements to the graphics system, but due to the hardware of the Xbox 360, XNA is still based on Direct3D 9 (not the newer versions, Direct3D 10 or 11). This is actually very good news for a beginner, since Direct3D 9 is much easier to learn than 10 or 11. Although XNA abstracts the C++-based DirectX libraries into the C#-based XNA Framework, there is still much DirectX-ish code that you have to know in order to build a capable graphics engine in XNA. While XNA 4.0 added WP7 support, it simultaneously dropped support for Zune (the portable multimedia and music player).

I have a Zune HD, and it's a nice device! It can play 720p HD movies and even export them to an HDTV via an adapter and HDMI cable. It plays music well too. But, like many consumers, I just did not have much incentive to go online and download games for the Zune. This is, of course, purely a subjective matter of opinion, but it's disappointing for game developers who put effort into making games for Zune. Fortunately, the code base is largely the same (thanks to XNA and C#), so those Zune games can be easily ported to WP7 now.

Rendering states, enumerations, return values, and so forth are the same in XNA as they are in Direct3D, so it could be helpful to study a Direct3D book to improve your skills as an XNA programmer!

The project templates for Windows Phone might surprise you—there are only two! We can build a Windows Phone game or a game library. All the other templates are related to the other platforms supported by XNA.

- Windows Phone Application (Visual C#)
- Windows Phone Databound Application (Visual C#)
- Windows Phone Class Library (Visual C#)
- Windows Phone Panorama Application (Visual C#)
- Windows Phone Pivot Application (Visual C#)
- Windows Phone Game (4.0) (Visual C#)
- Windows Phone Game Library (4.0) (Visual C#)
- Windows Game (4.0) (Visual C#)
- Windows Game Library (4.0) (Visual C#)
- Xbox 360 Game (4.0) (Visual C#)
- Xbox 360 Game Library (4.0) (Visual C#)
- Content Pipeline Extension Library (4.0)
- Empty Content Project (4.0) (Visual C#)

Let's build a quick XNA project for Windows Phone to see what it looks like. We'll definitely be doing a lot of this in upcoming chapters since XNA is our primary focus (the coverage of Silverlight was only for the curious—grab a full-blown Silverlight or Expression Blend book for more complete and in-depth coverage.

## Try It Yourself

## Creating Your First XNA 4.0 Project

Let's create a new XNA 4.0 project in Visual C# 2010, so we can use this as a comparison with the previous project created with Expression Blend. Follow these steps:

- 1. Create a new project. We'll be basing these tutorials around Visual Studio 2010 Express for Windows Phone. The processes will be similar to using the Professional version, but you will see many more project templates in the New Project dialog. Open the File menu and choose New Project. The New Project dialog is shown in Figure 2.9.

![](img/d41fcfb94f02022f7416ccf67661ae3f_45_0.png)

FIGURE 2.9 Creating a new XNA 4.0 project.

- 2. The new project has been created. Note, from Figure 2.10, the code that has been automatically generated for the XNA project. If you have ever worked with XNA before, this will be no surprise—the code looks exactly like the generated code for Windows and Xbox 360 projects!

FIGURE 2.10 The new XNA 4.0 project has been created.

![](img/d41fcfb94f02022f7416ccf67661ae3f_46_0.png)

- 3. Run the project with Build, Run, or by pressing F5. The emulator will come up, as shown in Figure 2.11. Doesn't look much—just a blue screen! That's exactly what we want to see, because we haven't written any game code yet.

- 4. Add a SpriteFont to the Content project. Right-click the content project, called XNA ExampleContent(Content) in the Solution Explorer. Choose Add, New Item, as shown in Figure 2.12.

![](img/d41fcfb94f02022f7416ccf67661ae3f_47_0.png)

FIGURE 2.11 Running the XNA project in the Windows Phone emulator.

![](img/d41fcfb94f02022f7416ccf67661ae3f_47_1.png)

FIGURE 2.12 Adding a new item to the content project.

- 5. In the Add Item dialog, choose the Sprite Font item from the list, as shown in Figure 2.13, and leave the filename as SpriteFont1.spritefont.

FIGURE 2.13 Adding a new SpriteFont content item to the project.

![](img/d41fcfb94f02022f7416ccf67661ae3f_48_0.png)

- 6. Create the font variable. The comments in the code listing have been removed to make the code easier to read. We'll dig into the purpose of all this code in the next hour, so don't be concerned with understanding all the code yet. Type in the two new bold lines of code shown here to add the font variable.

```
public class Game1 : Microsoft.Xna.Framework.Game
{
    GraphicsDeviceManager graphics;
    SpriteBatch spriteBatch;

    //new font variable
    SpriteFont font;

    public Game1()
    {
        graphics = new GraphicsDeviceManager(this);
        Content.RootDirectory = "Content";
        TargetElapsedTime = TimeSpan.FromTicks(333333);
    }
}
```

- 7. Load the font. Enter the two new lines shown in bold in the LoadContent method.

```
protected override void Initialize()
{
    base.Initialize();
}
```

