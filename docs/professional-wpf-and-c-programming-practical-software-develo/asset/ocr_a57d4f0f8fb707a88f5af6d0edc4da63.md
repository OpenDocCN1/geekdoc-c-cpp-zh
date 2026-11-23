For example, you can use the BMP, GIF, JPEG, PNG, or TIFF format. If the image is a PNG file and it includes an alpha channel, the image is rendered using the transparency defined in the alpha channel.

Now, you edit XOKRSplashScreen.pnp and draw new image or copy / paste image from any graphic software into XOKRSplashScreen.pnp as picture below.

![](bbox=[0.16, 0.225, 0.88, 0.53])

Note: You can create new window and add two label controls on the SplashScreen window and enter content XOKR Player and Version 5.0, Image as above picture.

By using the Show method with autoClose and topMost parameters, I will show you a demo on how the show SplashScreen window via the constructor or event of the parent window.

The following code example shows how to create and display a startup window by calling the SplashScreen object after InitializeComponent () method.

# SignIn constructor – C# Code

```
public SignIn()
{
    InitializeComponent();
}
```