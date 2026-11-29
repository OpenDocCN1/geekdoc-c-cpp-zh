The __tmain() function will require the same modifications as in our previous example. Only the name of the class will change. Listing 4-8 shows the code we'll use. We'll look at other ways of working with __tmain() in Part IV, but this technique works well enough for the examples now.

# Listing 4-8

```
// This is the entry point for this application
int _tmain(void)
{
    Animated* mainForm; // Create a copy of the main form.

    // Initialize the main form.
    mainForm = new Animated();

    // Start the application.
    Application::Run(mainForm);

    return 0;
}
```

All we need now is a class to do the work of animating the GIF. The Animated class appears in Listing 4-9.

# Listing 4-9

```
// Create a managed class for animating the GIF file.
__gc class Animated :
public Form
{
public:

    Animated(void)
    {
        // Initialize the form appearance.
        Text = "GIF Animation Example";
        ClientSize = Size::Size(478, 384);

        // Create a menu system.
        MainMenu* menu = new MainMenu();

        // File menu.
```