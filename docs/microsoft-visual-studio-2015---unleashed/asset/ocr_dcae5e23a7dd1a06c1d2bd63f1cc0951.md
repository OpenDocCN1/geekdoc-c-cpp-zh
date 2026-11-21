MVVM (see Figure 24.7) is relevant to the state discussion with Windows Phone because it allows us to wrap up all the data entities that our app cares about (in other words, all the Models) into a single ViewModel. We can then load/save that single ViewModel in reaction to the various lifecycle events.

![](bbox=[0.12, 0.15, 0.88, 0.47])

FIGURE 24.7 The Model-View-ViewModel architecture.

We'll pull all this together in a bit when we build our first sample application.

# Note

Although its core concepts are simple, it can take some active development time with MVVM before you fully understand its moving parts. It's beyond the scope of this chapter to furnish a full and in-depth treatment of MVVM, although it is core to Windows Phone—and XAML/WinRT development—in general. We recommend that you watch the brief video “Practical MVVM for Windows Phone” available on the Microsoft Channel 9 website (channel9.msdn.com).

# Moving from Silverlight to WinRT

Moving onto the new WinRT platform is not a zero-cost exercise for existing applications. The UI controls that you interact with are just one example of the API change between Windows Phone Silverlight and Windows Phone WinRT applications. Silverlight controls live within the Microsoft.Phone.Controls namespace, whereas WinRT components live under Windows.UI.Xaml. The UI elements are similar, but not the same.

There is another fact that is important to understand: WinRT for Windows and WinRT for Windows Phone are very similar APIs, but they are not identical. Although there is considerable overlap, there are items that exist in the phone library that don’t exist in the windows library, and vice versa. You can