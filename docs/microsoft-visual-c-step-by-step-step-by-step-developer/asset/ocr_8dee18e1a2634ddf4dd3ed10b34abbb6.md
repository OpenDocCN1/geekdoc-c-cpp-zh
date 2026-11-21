That's the basic plumbing of a simple UWP app. Of course, what makes a graphical app valuable is the way that it presents information to you. This isn't always as simple as it sounds. Designing an attractive and easy-to-use GUI requires specialist skills that not all developers have. (I know, because I lack them myself.) However, many graphic artists who do have these skills are not programmers, so although they might be able to design a wonderful user interface, they might not be able to implement the logic required to make it useful. Fortunately, Visual Studio 2022 makes it possible for you to separate the user interface design from the business logic so that a graphic artist and a developer can cooperate to build a really cool-looking app that also works well. All a developer has to do is concentrate on the basic layout of the app and let a graphic artist provide the styling.

# Implementing a scalable user interface

The key to laying out the user interface for a UWP app is to understand how to make it scale and adapt to the different form factors available for the devices users might run the app on. In the following exercises, you'll investigate how to achieve this scaling.

To lay out the page for the Customers app

+   1. Open the dropdown list box on the left side of the toolbar at the top of the Design View window.

The dropdown list box enables you to select the resolution and form factor of the design surface. There's also a pair of buttons that enable you to select the orientation (portrait or landscape) for devices that support rotations. (Many tablets and other handheld devices do, although desktops, Xbox, Surface Hub, IoT devices, and HoloLens devices don't.) The intent is to enable you to choose different options to quickly see how a user interface will appear on different devices.

![](bbox=[0.216, 0.582, 0.586, 0.922])