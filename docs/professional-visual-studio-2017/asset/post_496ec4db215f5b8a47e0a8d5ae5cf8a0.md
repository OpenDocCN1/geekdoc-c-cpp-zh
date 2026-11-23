
variable that references a WPF user interface element (to display the DataTip popup) and click the magnifying glass icon there.

![](img/4b094f2fedf2a850ca45ab75a3c83389_482_0.png)

### FIGURE 14-32

The WPF Visualizer is shown in Figure 14-33. On the left side of the window you can see the visual tree for the current XAML document and the rendering of the selected element in this tree below it. On the right side is a list of all the properties of the selected element in the tree, their current values, and other information associated with each property.

![](img/4b094f2fedf2a850ca45ab75a3c83389_482_1.png)

### FIGURE 14-33

Because a visual tree can contain thousands of items, finding the one you are after by traversing the tree can be difficult. If you know the name or type of the element you are looking for, you can enter this into the search textbox above the tree and navigate through the matching entries using the Next and Prev buttons. You can also filter the property list by entering a part of the property name, value, style, or type that you are searching for.
If you want to edit the property of a XAML document while you are debugging the application, you have a couple of choices. First, as previously mentioned, Visual Studio 2017 supports XAML Edit and Continue functionality. So you can go straight into the XAML markup, make the changes, and have them reflected in the runtime immediately.
Alternately, Visual Studio 2017 includes a Live Property Editor. This window (shown in Figure 14-34) is available through the Debug menu. When you select a XAML element (using either the Runtime Tools or the Live Visual Tree), the current property values of the selected element appear in this window. While not all of the properties can be modified (such as properties that are bound to variables or defined in a resource dictionary), some of the more common ones can.

![](img/4b094f2fedf2a850ca45ab75a3c83389_484_0.png)

### FIGURE 14-34

The result, for a XAML developer, is that the options available to help you tweak your user experience interactively have been greatly enhanced with Visual Studio 2017.

## SUMMARY

In this chapter you have seen how you can work with Visual Studio 2017 to build applications with WPF. You’ve learned some of the most important concepts of XAML, how to use the unique features of the WPF designer, looked at styling an application, and used the interoperability capabilities between WPF and Windows Forms.

## 15 Universal Windows Platform Apps

### WHAT'S IN THIS CHAPTER?

- The major characteristics and considerations of a Universal Windows Platform App
- Understanding the different Windows Universal templates
- The basic structure of a data-bound Universal Windows Platform App
- Utilizing platform contexts

### WROX.COM CODE DOWNLOADS FOR THIS CHAPTER

The wrox.com code downloads for this chapter can be found at www.wrox.com by searching for this book’s ISBN number (978-1-119-40458-3). The code and any related support files are located in their own folder for this chapter.

If you have been paying attention to the Windows development world in the last few years, you would be hard pressed to avoid the topic of Windows Universal Platform Apps. Except, of course, it hasn’t always been called Windows Universal Platform Apps. Depending on the year, you might recognize it as Metro Apps. Or Windows Store Apps. Or Portable Class Libraries. The technology was similar and the packaging changed a little, but under the cover, all of these technologies shared the same purpose: to allow a developer to target different platforms using as large a shared code base as possible.

But what exactly is a Windows Universal Platform App? Or, to use the shorter term, a Windows App? And more important, what tools and techniques are available in Visual Studio 2017 to enable you to create a Windows App? In this chapter you'll learn the basic components of Windows Apps, as well as how to create them using Visual Studio 2017.

### WHAT IS A WINDOWS APP?

Officially, a Windows App is an application built on the Universal Windows Platform (UWP). And UWP is the app platform for Windows 10. By itself, this doesn’t sound overly impressive or different. However, what it really means is that using a single API set, a single app package, and a single store, you can deliver your application to all Windows 10 devices. This includes PCs, tablets, phones, Xbox, HoloLens, and more. The development goal is to write the application logic against a single API and use different screen sizes and interaction models (touch, mouse, keyboard, game controller, and so on) to handle the separate devices. Users get an experience that is consistent across all devices, while developers can minimize their code base and still deliver on a variety of devices.

Also on the developer side is the flexibility that UWP offers in terms of code platform. You are not forced to use C# and XAML. For example, you can choose JavaScript, Unity, or C++. All of these are supported and result in an application that will run on the different devices. Happiness abounds for all.

When you look at a Windows App, the first visual impression is one of consistency and elegance. The navigation paradigms are intuitive. The applications (see Figure 15-1) fill the entire window, providing an immersive experience for the user.

![](img/4b094f2fedf2a850ca45ab75a3c83389_487_0.png)

### FIGURE 15-1

From a technology perspective, developers can create Windows Apps using languages with which they are already familiar. This includes C#, Visual Basic, JavaScript, and C++. But before getting into the technical side, look at the traits that make up a Windows App:

- Surfacing the content
- Snapping
- Scaling
- Semantic zoom
- Tiles
- Embracing the cloud

### Content before Chrome

The purpose of your application is to surface content. It doesn’t matter if that information is an RSS feed, pictures coming from your camera, or data retrieved from your corporate database; what the user cares about is the content. So when you design a Windows App, focus needs to be placed on surfacing the content.

One way to accomplish this is to use layout to improve readability. This typically involves leaving breathing space between the visual elements. Use typography to create the sense of hierarchy instead of the typical tree view commonly found in non–Windows Apps. In general, this is done by arranging the visual elements into a graduated series. It takes advantage of how the human mind organizes things. When you look at a screen, you generally notice the big and bold things first. As a result, the most important visual elements in your design should also be the biggest and boldest. You also mentally group elements together if they are visually segregated from other elements. So if you want to create a two-level hierarchy, you can create a number of large areas spaced to be obviously independent. Then within the large area, you can place smaller areas. And if you want, you can add more levels by embedding additional elements in the already existing areas.

### Snap and Scale

A Windows App is designed to be used in a number of different configurations. The desktop or laptop configuration that you’re used to is fine. But it is instructive to consider how your application can appear in other form factors. For example, Windows App could be available on a number of tablet devices, including the Surface. While running on a tablet, your application is going to be moved from landscape to portrait and back again. Although not every application needs to be this flexible (games, for example, are typically oriented in one direction), many can benefit from flowing between the different orientations.

Along with orientation, you also need to consider screen resolution. One of the benefits of Windows 10 is that the low end of screen resolution is 1024 × 768, and you have no more concerns about needing to support 800 × 640. However, there is still a decent range of resolutions that you need to consider: Two displays with the same resolution may not have the same pixel density (that is, pixels per square centimeters).

Even more important is how the user interface works at lower resolutions. Windows 10 is designed for touch. On low-resolution screens, you need to ensure that your touchable controls are still easily touchable — that is to say, not too small and not too close to other
