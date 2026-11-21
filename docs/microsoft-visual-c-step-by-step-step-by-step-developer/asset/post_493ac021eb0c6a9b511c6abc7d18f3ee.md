
In Solution Explorer, notice another source file: App.xaml. If you expand the node for this file, you'll see another file called App.xaml.cs. In a UWP app, the App.xaml file provides the entry point at which the application starts running. If you double-click App.xaml.cs in Solution Explorer, you should see some code that looks similar to this:

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;
using System.Runtime.InteropServices.WindowsRuntime;
using Windows.ApplicationModel;
using Windows.ApplicationModel.Activation;
using Windows.Foundation;
using Windows.Foundation.Collections;
using Windows.UI.Xaml;
using Windows.UI.Xaml.Controls;
using Windows.UI.Xaml.Controls.Primitives;
using Windows.UI.Xaml.Data;
using Windows.UI.Xaml.Input;
using Windows.UI.Xaml.Media;
using Windows.UI.Xaml.Navigation;

namespace HelloWorldWP
{
    /// <summary>
    /// Provides application-specific behavior to supplement the default Application class.
    /// </summary>
    sealed partial class App : Application
    {
        /// <summary>
        /// Initializes the singleton application object.  This is the first line of authored code
        /// executed, and as such is the logical equivalent of main() or WinMain().
        /// </summary>
        public App()
        {
            this.InitializeComponent();
            this.Suspending += OnSuspending;
        }
        /// <summary>
        /// Invoked when the application is launched normally by the end user.  Other entry points
        /// will be used such as when the application is launched to open a specific file.
        /// </summary>
        /// <param name="e">Details about the launch request and process.</param>
        protected override void OnLaunched(LaunchActivatedEventArgs e)
        {
            Frame rootFrame = Window.Current.Content as Frame;
            // Do not repeat app initialization when the Window already has content,
            // just ensure that the window is active
            if (rootFrame == null)
            {
                // Create a Frame to act as the navigation context and navigate to the first page
                rootFrame = new Frame();
            }
            rootFrame.NavigationFailed += OnNavigationFailed;

            if (e.PreviousExecutionState == ApplicationExecutionState.Terminated)
            {
                // TODO: Load state from previously suspended application
            }

            // Place the frame in the current Window
            Window.Current.Content = rootFrame;

            if (e.PrelaunchActivated == false)
            {
                if (rootFrame.Content == null)
                {
                    // When the navigation stack isn't restored navigate to the first page,
                    // configuring the new page by passing required information as a navigation
                    // parameter
                    rootFrame.Navigate(typeof(MainPage), e.Arguments);
                }

                // Ensure the current window is active
                Window.Current.Activate();
            }
        }

        /// <summary>
        /// Invoked when Navigation to a certain page fails
        /// </summary>
        /// <param name="sender">The Frame which failed navigation</param>
        /// <param name="e">Details about the navigation failure</param>
        void OnNavigationFailed(object sender, NavigationFailedEventArgs e)
        {
            throw new Exception("Failed to load Page " + e.SourcePageType.FullName);
        }

        /// <summary>
        /// Invoked when application execution is being suspended. Application state is saved
        /// without knowing whether the application will be terminated or resumed with the contents
        /// of memory still intact.
        /// </summary>
        /// <param name="sender">The source of the suspend request.</param>
        /// <param name="e">Details about the suspend request.</param>
        private void OnSuspending(object sender, SuspendingEventArgs e)
        {
            var deferral = e.SuspendingOperation.GetDeferral();
            //TODO: Save application state and stop any background activity
            deferral.Complete();
        }
    }
}
```

Much of this code consists of comments (the lines beginning `//`) and other statements that you don't need to understand just yet, but the key elements are located in the OnLaunched method, highlighted in bold. This method runs when the application starts, and the code in this method causes the application to create a new Frame object, display the MainPage form in this frame, and then activate it. It's not necessary at this stage to fully comprehend how this code works or the syntax of any of these statements, but it's helpful to simply appreciate that this is how the application displays the form when it starts running.

## Adding code to the graphical application

Now that you know a little bit about the structure of a graphical application, the time has come to write some code to make your application actually do something. In the next exercise, you’ll write C# code that runs when the user selects the OK button. This code will display a personalized greeting, using the name entered by the user in the TextBox control.

### To write the code for the OK button

- 1. Double-click the **MainPage.xaml** file in Solution Explorer to open the form in the Design View window.
- 2. In the Design View window, select the **OK** button on the form to select it.
- 3. In the Properties window, select the **Event Handlers** button. This button displays an icon that looks like a bolt of lightning.

![](img/9e8943a8ec32fe260d556824a524bdf0_72_0.png)

The Properties window displays a list of event names for the **Button** control. An event indicates a significant action that usually requires a response, such as the user selecting the button. You can write your own code to perform this response.

- 4. In the box adjacent to the Click event, type **okClick**, and press **Enter**.

The MainPage.xaml.cs file appears in the Code and Text Editor window, and a new method named okClick is added to the MainPage class. The method looks like this:

```csharp
private void okClick(object sender, RoutedEventArgs e)
{
}
```

Don't worry too much about the syntax of this code just yet; you will learn all about methods in Chapter 3.

- 5. Scroll up and add the following using directive shown in bold to the list at the top of the file (the ellipsis character [...] indicates statements that have been omitted for brevity):

```csharp
using System;
...
using Windows.UI.Xaml.Navigation;
using Windows.UI.Popups;
```

- 6. Return to the okClick method and add the code shown here in bold:

```csharp
private void okClick(object sender, RoutedEventArgs e)
{
    MessageDialog msg = new MessageDialog("Hello <userName.Text>");
    _ = msg.ShowAsync(); // Display the message box, but ignore the value returned
}
```

This code will run when the user selects the OK button. Again, don't worry too much about the syntax. Just be sure you copy the code exactly as shown, you'll find out what these statements mean in the next few chapters. The key things to understand are that the first statement creates a MessageDialog object with the message "Hello <YourName>" where <YourName> is the name that you type into the TextBox control on the form. The second statement displays the MessageDialog, causing it to appear on the screen. The MessageDialog class is defined in the Windows.UI.Popups namespace, which is why you added it in step 5.

**Note** The ShowAsync() method returns a value, but in this example, you aren't interested in what this value is. You simply want to use the method to display the message. In cases such as this, the syntax `_ =` indicates that the value should be discarded. If you omit these two characters, the code will still work, but Visual Studio will display a warning. Visual Studio does this by adding a wavy green line under the entire statement. If you hover over this line of code, Visual Studio displays a warning message that states, "Because this call is not awaited, execution of the current method continues before the call is completed. Consider applying the 'await' operator to the result of the call. Expression value is never used." Essentially, this alerts you to the fact that your call is ignored the return value, but you might not be aware of this. In cases such as this, it's always better to be explicit and highlight that you're intentionally ignoring the return value. This syntax is called a discard.

- 7. Select the MainPage.xaml tab above the Code and Text Editor window to display the form in the Design View window again.

- 8. In the lower pane displaying the XAML description of the form, examine the Button element, but be careful not to change anything. Notice that it now contains an attribute named Click that refers to the okClick method.

```xml
<Button x:Name="ok" ... Click="okClick" />
```

- 9. On the Debug menu, select Start Debugging.
