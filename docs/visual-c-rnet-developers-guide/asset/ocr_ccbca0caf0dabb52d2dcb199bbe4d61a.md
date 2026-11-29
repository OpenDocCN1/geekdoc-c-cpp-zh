```
return 0;
}
```

As you can see, the `__main()` function creates an instance of the ManagedGraph class (we'll create this class in the next section) and uses it to start the application. The **Application::Run()** method starts the application and enables it to continue running. The two main methods for stopping the application once you start it are to call **Application::Exit()** or close the main form. The only reason that closing the main form is that the application returns from the **Application::Run()** call and there's nothing more to process. We'll use this particular form of `__main()` for many of the examples in the book. However, Chapters 12, 13, and 14 will expand on this part of the application development process somewhat.

# Creating the ManagedGraph Class

Every windowed application you create will contain a minimum of one class. This class will contain the code for the main form of your application. It doesn't matter what type of application you want to create. (Creating dialog-based applications is the easiest route to start with.) Listing 4-6 contains the main form class for this example.

# Listing 4-6

```
// Create a managed class for handing the display.
__gc class ManagedGraph :
    public Form
{
public:
    ManagedGraph(void)
    {
        // Initialize the form appearance.
        Text = "Managed Graphic Example";
        ClientSize = Size::Size(478, 384);

        // Create a menu system.
        MainMenu* menu = new MainMenu();

        // File menu.
        MenuItem* FileItem = menu->MenuItems->Add("&File");
        FileItem->MenuItems->Add("&Exit",
            new EventHandler(this, OnFileExit));

        // Display menu.
```