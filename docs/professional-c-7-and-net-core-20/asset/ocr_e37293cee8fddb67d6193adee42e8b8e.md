![](bbox=[0.15, 0.09, 0.82, 0.38])

# FIGURE 33-24

# NAVIGATION

If your application is composed of multiple pages, you need the ability to navigate between these pages. There are different application structures to navigate, such as using a hamburger button to navigate to different root pages, or to use different tabs and replace tab items.

If you need to provide a way for the user to navigate, the heart of the navigation is the Frame class. The Frame class enables the user to navigate to specific pages using the Navigate method and optionally pass parameters. The Frame class keeps a stack of the pages to which the user has navigated, which makes it possible to go back, go forward, limit the number of pages in the stack, and more.

An important aspect of navigation is having the ability to navigate back. The following sections show you the Windows 10 way of using back navigation.

# Navigating to the Initial Page

Let's start creating a Windows app with multiple pages to navigate. The template-generated code contains the OnLaunched method within the App class where a Frame object gets instantiated and then used to navigate to the MainPage by calling the Navigate method (code file PageNavigation/App.xaml.cs):

```
protected override void OnLaunched(LaunchActivatedEventArgs e)
{
    Frame rootFrame = Window.Current.Content as Frame;
    if (rootFrame == null)
    {
        rootFrame = new Frame();
```