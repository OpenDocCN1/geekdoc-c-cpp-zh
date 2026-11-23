# # UIWindow

An iPhone OS application generally has only one window — it provides the background upon which the rest of your user interface is displayed. Unlike windows in a desktop operating system, the `UIWindow` class has no “chrome” (no title bar; resize handles; borders; or minimize, maximize, or close buttons) and must always fill the entire screen. The only adornment is the status bar at the top of your window, which you can optionally show or hide.

When you create a new application solution in MonoDevelop it automatically adds `MainWindow.xib` to your project, which contains a `UIWindow` instance called `window`. It also adds the `AppDelegate .FinishedLaunching` method that includes the line `window.MakeKeyAndVisible()`, which shows the window.

It is possible to create a window directly in code. Listing 4-1 shows the simplest possible MonoTouch application requiring no Interface Builder files in order to display some text on the screen. Most examples in this book _do_ use Interface Builder in the examples, but it’s worthwhile remembering that you can always accomplish the same effect constructing your `UIView` objects in code.

![](bbox=[0.1, 0.42, 0.14, 0.48])

```
LISTING 4-1: Creating UIWindow in code (Window01/AppController.cs)
using System;
using MonoTouch.Foundation;
using MonoTouch.UIKit;
namespace Window01
{
	[Register("AppController")]
	public class AppController : UIApplicationDelegate
	{
		UIWindow window;
		public override void FinishedLaunching (UIApplication app)
		{
			window = new UIWindow (UIScreen.MainScreen.Bounds)
			{
				new UILabel (new System.Drawing.RectangleF (50,150,230,100))
				{
					Text = "Hello world"
				};
				window.MakeKeyAndVisible();
			};
		}
	}
	class HelloWorld
	{
		static void Main (string[] args)
		{
			UIApplication.Main (args, null, "AppController");
		}
	}
}
```

UIWindows should always fill the entire screen, hence the use of `UIScreen.MainScreen.Bounds` to size the window.