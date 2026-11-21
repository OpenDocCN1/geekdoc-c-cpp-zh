
## An app that follows the basic design principles

![](img/02fb839fef7d0d6dbcc9389ed7c298da_810_0.png)

## The basic design principles

- Focus on content by eliminating unnecessary elements such as borders, lines, background images, and graphical effects.
- Use digital representations of objects instead of ones that mimic the real world to keep your apps simple and easy to use.
- Display information in a readable format using appropriate fonts, font sizes, colors, and white space.
- Use animation that serves a purpose, helps the user understand the app, and is responsive to user interactions.
- Place commands that are related to the current context in prescribed areas of the screen that can be displayed on demand.
- Provide for manipulating content through touch using the prescribed set of gestures.

## Description

- Windows Store apps run in a single, chromeless window that fills the entire screen by default.
- Windows Store apps work with touch input as well as traditional mouse and keyboard input.

page. Fortunately, the Windows 8 operating system and the Visual Studio controls for Windows 8 style apps provide for all of the standard gestures by default. Before I go on, you should notice that the Bing Weather app shown in figure 26-1 occupies the entire screen. All Windows 8 apps are displayed this way by default. Although they can be displayed in other view states as described later in this chapter, the window for a Windows 8 app never has any chrome such as a frame or header. Because of that, you have to use special touch, mouse, or keyboard input to interact with the windows. To close a window, for example, you can use your finger or the mouse to drag from the top of the window to the bottom of the window.

## How to use the app bar

As I just mentioned, each page of a Windows Store app should display only its most frequently used functions by default. All other functions related to a page should be placed in an app bar at the bottom of the page. An app bar is a special type of Windows 8 control, and Microsoft provides guidelines for the organization and placement of the commands in an app bar.

In figure 26-2, you can see that the app bar for the Bing Weather app contains two buttons. The first one lets the user change the temperatures that are displayed to Celsius if they’re currently displayed in Fahrenheit and to Fahrenheit if they’re displayed in Celsius. In other words, the button that’s displayed depends on the current context. The second button lets you refresh the display.

Notice that both buttons on the app bar include an icon that adheres to the Windows 8 design principles and text that makes the purpose of the button clear. Windows 8 provides a large variety of buttons you can use, but you can also create your own buttons if the standard buttons don’t provide the function you need. For example, the Refresh button on the app bar in this figure is a standard button, but the Change to Celsius button isn’t.

## How to use the nav bar

A nav bar is a special type of app bar that’s displayed at the top of a page. A nav bar is used to navigate directly to another page of an application. For example, the Bing Weather app shown in figure 26-2 includes a nav bar with three buttons. The first one displays the home page, which is the page that’s currently displayed. The second one displays a page that lists all the places the user has selected to display weather for, lets the user select which place is displayed on the home page, and lets the user add new places. And the third one displays a world map that shows the weather in major cities and lets the user select a location to display on the home page.

Like the app bar for this application, the buttons in the nav bar include a digital icon. They also include text that makes it clear what page will be displayed when the user selects the button. Notice that the button for the home page has a light outline around it to indicate that the home page is currently displayed.

## The app bar and nav bar for the Bing Weather app

![](img/02fb839fef7d0d6dbcc9389ed7c298da_812_0.png)

## How to use the app bar

- You use the app bar for commands that you want users to be able to display on demand.
- The commands that are displayed in an app bar should be based on the current context. You can use C# code to determine what commands are visible and enabled.
- The commands in the app bar are typically buttons. However, an app bar can include other types of controls as well.
- Each button in an app bar includes an icon and a description. Windows 8 provides a variety of standard buttons you can use, but you can also create your own.

## How to use the nav bar

- You use the nav bar to navigate directly to other pages of an application. The pages are typically represented by large icons, and the button for the current page is typically highlighted in some way.

## Description

- The application bar, or app bar, is a special type of control that you can add to the pages of your applications. An app bar typically appears at the bottom of the page.
- When you create an app bar, you should follow the Microsoft guidelines for the organization and placement of commands.
- A navigation bar, or nav bar, is a special type of app bar that appears at the top of the page.
- The app bar and nav bar are displayed when the user swipes from the top or bottom edge of the screen, right-clicks on the screen, or presses Windows+Z.

## How to use the charms

Figure 26-3 shows the charm bar that's provided by Windows 8 to access common operating system functions and settings. The table in this figure describes the purpose of each charm in the charm bar. For example, you can use the Search charm to search for applications, files, and settings with the text you enter, you can use the Start charm to switch between an application and the Windows 8 Start screen (this is the screen that lets you launch applications), and you can use the Settings charm to change a variety of computer and application settings.

When you develop your own app, you'll want to at least customize the Settings charm so it contains information about the app. For example, the Settings charm for the Bing Weather app lets you change options for the app, display information about the app, display credit information for the images used by the app, send feedback about the app, display terms of use, display a privacy statement, and display permissions for the app. The settings you provide depend on your app.

## The charm bar for the Weather app

![](img/02fb839fef7d0d6dbcc9389ed7c298da_814_0.png)

## The charms in the Windows charm bar

| Charm | Description |
| :--- | :--- |
| Search | Lets users search for apps, files, and settings with the text they enter. You can set up your own app so it can be searched. |
| Share | Lets users share data in your app with another app. |
| Start | Displays the Windows 8 Start screen if an app is displayed, or displays the last app you were using if the Start screen is displayed. |
| Devices | Lets you access and control external hardware devices. |
| Settings | Lets you control the network you're using, the volume of the speakers, the brightness of the screen, the power options, and a variety of other computer settings. You can also add custom settings for your own apps. |

## Description

- The charm bar provides access to common operating system functions and settings. The charm you're most likely to customize for your Windows Store apps is the settings charm.
- When you display the charm bar, an information box opens in the lower left corner of the screen. This box indicates the current date and time, the strength of your network signal, and the remaining battery power.

## The four application view states

Earlier in this chapter, I mentioned that a Windows 8 app occupies the entire screen by default. This is true whether the screen is in a horizontal, or landscape, orientation as you've seen so far in this chapter, or a vertical, or portrait, orientation. An application that occupies the entire screen in one of these orientations has one of the first two view states listed in figure 26-4: full-screen landscape or full-screen portrait.

If a screen is displayed in landscape orientation and has a resolution of at least 1366 pixels, it can also be used to display an application in a snapped or filled view state. In the snapped view state, an application occupies just 320 pixels at one side of the screen. In this figure, for example, the Bing Weather app is displayed in snapped view.

When one application is displayed in snapped view state, another application can be displayed in filled view state. In this view state, the application occupies the portion of the screen that isn't occupied by the application in snapped view state. In this figure, the Bing Maps app is displayed in filled view state.

Because an application can be displayed in any of these four view states, it may need to provide a different layout for each state. For example, if you compare the Bing Weather app in this figure to the ones shown in the previous figures, you'll see that its layout has changed so the weather forecast for the week is displayed in a vertical rather than a horizontal layout. In addition, some of the information, such as the hourly forecast, has been omitted.

To make it easy to provide for these different view states, Visual Studio can generate starting code for each of them. Then, you can make additional changes to the layout for each view state as necessary. You'll learn about the tools you use to do that later in this chapter.
