screenshots on your machine as you navigate through the application pages. You will upload them when you publish the application.

+   Create App Packages—The app package is just what it sounds like: it is a package that contains all the components of your application. This is actually what Windows Store users will download when they choose to install your app. Selecting this option will create the appropriate package on your machine so you can upload it to the store later.

+   Upload App Packages—This option enables you to create a new release of your app into the Windows Store with the latest and greatest package.

When your application is finally published, you can expect its landing page to look something like Figure 23.26.

![](bbox=[0.125, 0.292, 0.875, 0.548])

FIGURE 23.26 The Kindle app in the Windows Store.

As a final word, please visit this book’s download site (http://informit.com/title/9780672337369 or just search for the book title on InformIt.com) to get the complete source code for the XAML image viewer application. The final application adds some fit and finish to the walk-through presented here, including an app tile and a restyled rating slider control. Listings 23.1 and 23.2 provide the XAML and C# code for the MainWindow page, and Listings 23.3 and 23.4 provide the XAML and C# code for the ImageDetails page.

# LISTING 23.1 The Image Viewer XAML Code: MainPage.xaml

Click here to view code image

```
<Page
    x:Class="XamlImageViewer.MainPage"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
```