![](bbox=[0.123, 0.071, 0.378, 0.332])

![](bbox=[0.432, 0.112, 0.878, 0.272])

FIGURE 24.3 Portrait versus landscape orientation modes.

# The Programming Model

Just like other Visual Studio development scenarios, application architecture for the Windows Phone platform consists of three major components:

+   Events, application user interfaces (APIs), UI elements, and code models exposed by the operating system

+   The runtime libraries for implementing functionality

+   Logic, custom code, and UI elements that you write (in other words, your app)

All those components are running on top of the operating system kernel itself (see Figure 24.4).

![](bbox=[0.143, 0.568, 0.858, 0.835])

FIGURE 24.4 Windows Phone architecture.

For Phone apps, there are two different runtimes that you can choose if you want to focus on managed code, XAML applications: the Silverlight framework or the Windows Runtime Library (WinRT). For either, you have the