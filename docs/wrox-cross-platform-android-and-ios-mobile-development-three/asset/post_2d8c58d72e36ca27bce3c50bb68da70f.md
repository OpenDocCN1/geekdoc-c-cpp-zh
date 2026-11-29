
Listing 4-12 shows the class being used for each of the tabs. It is very similar to the UIScrollView example, except that we have discarded the XIB and created the view entirely in C# code.

### LISTING 4-12: TabBar02\MyImageViewController.cs

```
public class MyImageViewController : UIViewController
{
    UIScrollView ViewPort;
    string ImageName;
    public MyImageViewController (string imageName)
    {
        ImageName = imageName;
    }
    public override void ViewDidLoad ()
    {
        ViewPort = new UIScrollView(this.View.Bounds);

        UIImage image = UIImage.FromFile(ImageName);
        UIImageView imageView = new UIImageView(image);
        ViewPort.PagingEnabled = false; // freeform scrolling
        ViewPort.AddSubview(imageView);
        ViewPort.ContentSize = imageView.Frame.Size;
        ViewPort.ViewForZoomingInScrollView = delegate (UIScrollView sender)
        { // could use a higher resolution copy here
            return imageView;
        };
        ViewPort.ZoomScale = 0.8f; // after assigning delegate

        this.View.AddSubview(ViewPort);
    }
}
```

## UINavigationController

UINavigationController is used to manage multiple views that are related (such as drilling down into related information, which can be seen in the iPod application’s Artist ➝ Album ➝ Song navigation). The controller keeps track of the views as though they are in a “stack” — when you make a selection that view is “pushed” onto the top of the stack, but you can always “pop” it off and return to the previous view.

The download example NavigationController01 is based on the MonoDevelop application template for Navigation-based applications. When you create the solution it is prepopulated with two XIB files:

- MainWindow.xib already contains an instance of UINavigationController and associated objects (UINavigationBar and UINavigationItem)
- RootViewController.xib initially contains a UITableViewController. However, they are covered in Chapter 6, so this example uses some UIButtons on a plain UIViewController instead.

It also contains three View Interface Definition with Controller classes (View1Controller, View2Controller, and View3Controller). On the views for these controllers we need some labels to identify the views and buttons to navigate between them, using the UINavigationController in MainWindow.xib. Figure 4-23 shows the final navigation sequence.

![](img/8f0825854326e68f873b72966000c7ec_112_0.png)

Figure 4-24 shows the MainWindow.xib view hierarchy that is automatically created. To make the navigation controller work you just need to add two buttons to the RootViewController.xib and wire them up. The code is shown in Listing 4-13: each button creates another view controller and pushes it onto the navigation stack.

![](img/8f0825854326e68f873b72966000c7ec_112_1.png)

### LISTING 4-13: NavigationController01\RootViewController.xib.cs

```
public override void ViewDidLoad ()
{
    this.Title = "Nav Example"; // shown top of screen, and 'back' button
    View1Button.TouchUpInside += delegate
    {
        var vc1 = new View1Controller ();
        vc1.Title = "View1"; // shown top of screen, and 'back' button
        this.NavigationController.PushViewController(vc1, true);
    };
    View2Button.TouchUpInside += delegate
    {
        var vc2 = new View2Controller ();
        vc2.Title = "View2"; // shown top of screen, and 'back' button
        this.NavigationController.PushViewController(vc2, true);
    };
}
```

Note that when a view is pushed onto the stack, the UINavigationBar across the top of the screen displays that view’s Title, and the UINavigationItem acting as the Back button displays the Title of the previous view controller.

The following listings show two of the view controllers that also form part of this navigation stack. The code in Listing 4-14 creates another view controller and pushes it onto the navigation stack.

### LISTING 4-14: NavigationController01\View1Controller.xib.cs

```
public override void ViewDidLoad ()
{
    View3Button.TouchUpInside += delegate
    {
        var vc3 = new View3Controller ();
        vc3.Title = "View3"; // shown top of screen, and 'back' button
        this.NavigationController.PushViewController(vc3, true);
    };
}
```

Listing 4-15 demonstrates the “back to start” method PopToRootViewController. If your navigation stack is particularly deep, you might want to provide the user with an option to start over, without having to touch the Back button in the navigation bar multiple times.

If you wish to mimic the behavior of the automatically provided “back” button in the navigation bar, the PopViewControllerAnimated method takes the user back to the previously displayed view.

### LISTING 4-15: NavigationController01\View3Controller.xib.cs

```
public override void ViewDidLoad ()
{
    PopViewButton.TouchUpInside += delegate
    { // back to the 'base' view
        this.NavigationController.PopToRootViewController(true);
    };
    PopOneButton.TouchUpInside += delegate
    { // pop one view - same behavior as 'back' button
        this.NavigationController.PopViewControllerAnimated(true);
    };
}
```

Navigation controllers are a particularly powerful class that lets you easily create user-friendly hierarchies of information. They are used throughout the built-in applications.

UINavigationController is covered again in Chapter 6 because it is frequently coupled with UITableView where the table rows are used to present lists of navigation options.

## SUMMARY

This chapter has introduced some of the fundamental building blocks of iPhone OS applications:

- UIWindow, UIView, and UIViewController are the underlying elements of the operating system's presentation of your code.
- UITabBarController and UINavigationController form the basis of most multi-view applications.

The remainder of the classes complement those in Chapter 3. Together these two chapters have introduced almost all the user interface elements you need to construct great iPhone OS applications.

## Working with Data on the iPhone

### WHAT'S IN THIS CHAPTER?

- Working with the SQLite database engine using ADO.NET
- Working with remote data using SOAP-based web services
- Working with REST-style web services using XML and JSON
- Storing data

Data is the lifeblood of applications. The application might be an app to interact with Twitter, an instant message application, or your own personal address book. This chapter looks at the SQLite database engine as well as strategies to store data off the device on a central server through SOAP and REST without tying up the user interface.

> This chapter is not an overview of ADO.NET, SOAP, or REST. The goal of this chapter is to show that the basic features work and help in areas that are specific to the iPhone.

### WORKING WITH SQLITE

SQLite is an embedded data engine running in the iPhone and is the native database on the iPhone. It is different from client-server style databases, such as SQL Server, Oracle, and DB/2. With a client-server style database, a query, or operation, is sent to the database engine, the operation is performed, and the result is sent back to the client. With this type of database engine, the database runs in a separate process and typically on a separate machine. SQLite does not run on a separate machine; it runs on the same machine, the iPhone, and runs in the same process as the application. SQLite is embedded in the application and linked to the app during the compilation process. Calls made to SQLite are not made over a network, but stay on the physical device. SQLite uses SQL (Structured Query Language) to interact with it. Another good feature of SQLite is that it is 100 percent free.

This chapter is not meant to be an introduction to the SQL language, databases, tables, columns, data types, foreign keys, rows, or any other type database feature. The reader is expected to understand these concepts.

### Using Mono.Data.Sqlite

The data provider for SQLite is contained within the Mono.Data.Sqlite assembly. This assembly provides support for SQLite version 3. The assembly is intended for ADO.NET 2.0, which isn't a problem for writing an application in MonoTouch. For the purposes of this chapter, we use a connection string of Data Source=filename.db3.

> The code for the SQLite database example is taken from the Sqlite MonoDevelop project, which is available as part of this chapter's download from www.wrox.com.
>
> This example does authentication against Twitter. As a result, you need to change the private variables TwitterUserId and TwitterPassWord that are in the Main.cs file

### Setting Up a Database

The first step in getting an app to work with SQLite is to set up the database. With server-based databases, this is done a single time by a DBA. With SQLite, the creation of a database must be done on the initial run of an application on a device and it must be done on each device that the application runs on. Because the application must run on the end user's device, the database setup process must work without user intervention and it must run within the time constraints of the device. Take a look at some code that creates a database:

```
string DatabaseName = "TwitterData.db3";
string documents = Environment.GetFolderPath(Environment.SpecialFolder.Personal);
string db = Path.Combine(documents, DatabaseName);
bool exists = File.Exists(db);
if (!exists)
{
    SqliteConnection.CreateFile(db);
}
```

Found in the Sqlite/Main.cs file of the download

This code creates a database through the following steps:

- 1. A string with the folder name of the personal folder on the iPhone is determined.
- 2. A string with the full path plus filename to the database is created.
- 3. If the file does not exist, the database is created by calling the CreateFile() static method of the SqliteConnection object.
