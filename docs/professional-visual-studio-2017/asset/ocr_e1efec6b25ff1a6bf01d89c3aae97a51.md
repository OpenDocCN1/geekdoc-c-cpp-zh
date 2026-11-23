![](bbox=[0.26, 0.09, 0.74, 0.29])

# FIGURE 15-9

The options available in the dialog allow you to specify the network cost type (unknown, unlimited, fixed, or variable), the data limit status (under, approaching, or over the data limit), and the roaming state (roaming or not roaming). When you click on the Set Properties button, the NetworkStatusChanged event is raised and you can see what happens to your application.

The code you write to implement a Windows App is pretty much the same as the code you would write for any other type of project. The caveat is that, in projects that target a specific platform, you will write code specific to those platforms. And in the projects that are shared between different platforms, you will write code that is common across the platforms.

Keep in mind, however, that the delineation between platform-specific and shared code is not always so clean cut. It may be necessary for you to include some platform-specific considerations within your shared project. To accommodate that, there are a couple of conditional compilation constants that are available for use. By wrapping the platform-specific code in the appropriate compilation block (shown next), you can place the code into a common project that will only be active when it’s built into the corresponding platform package.

```
public string SayHello()
{
    var greeting = "Hello from {0}!";

#if WINDOWS_APP
    greeting = string.Format(greeting, "Windows");
#endif
```