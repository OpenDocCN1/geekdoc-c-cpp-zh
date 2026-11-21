# The four application view states

Earlier in this chapter, I mentioned that a Windows 8 app occupies the entire screen by default. This is true whether the screen is in a horizontal, or landscape, orientation as you've seen so far in this chapter, or a vertical, or portrait, orientation. An application that occupies the entire screen in one of these orientations has one of the first two view states listed in figure 26-4: full-screen landscape or full-screen portrait.

If a screen is displayed in landscape orientation and has a resolution of at least 1366 pixels, it can also be used to display an application in a snapped or filled view state. In the snapped view state, an application occupies just 320 pixels at one side of the screen. In this figure, for example, the Bing Weather app is displayed in snapped view.

When one application is displayed in snapped view state, another application can be displayed in filled view state. In this view state, the application occupies the portion of the screen that isn't occupied by the application in snapped view state. In this figure, the Bing Maps app is displayed in filled view state.

Because an application can be displayed in any of these four view states, it may need to provide a different layout for each state. For example, if you compare the Bing Weather app in this figure to the ones shown in the previous figures, you'll see that its layout has changed so the weather forecast for the week is displayed in a vertical rather than a horizontal layout. In addition, some of the information, such as the hourly forecast, has been omitted.

To make it easy to provide for these different view states, Visual Studio can generate starting code for each of them. Then, you can make additional changes to the layout for each view state as necessary. You'll learn about the tools you use to do that later in this chapter.