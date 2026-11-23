When you create a tile for your application you can update it programmatically. These Active Tiles add additional interactivity to your app while it is tombstoned, or between application loads (tombstoning is explained in more detail in the next section). You can configure the tile for the front and back sides (as of Windows Phone 7.1; before that it was only one-sided), a badge count on the front (Figure 8-5), and text content on the back (Figure 8-6). You can also configure backgrounds for both faces. Resolution of these tiles is 173 × 173 pixels and images will be stretched to that size. You can use .png or .jpg, but only .png will allow transparency.

![](bbox=[0.686, 0.096, 0.933, 0.226])

![](bbox=[0.686, 0.246, 0.933, 0.366])

You can use the ShellTile APIs (http://msdn.microsoft.com/.com/en-us/library/hh202948(v=vs.92).aspx) to update the application tile, or create, update, or delete active tiles from user interaction. Push Notifications with the correct XML format will update the tile. You can also schedule a set of updates to your tiles using ShellTileSchedule APIs. Inside your schedule you can set interval, links to remote content for your update, start time, and recurrence limits.

Your application can also have secondary tiles. These tiles link to specific functionality or views in your app. They are added using the same APIs, but are created as the result of user interaction versus the application tile that will always be there when the app is pinned.

# Tombstoning

Tombstoning is Windows Phone 7’s answer to multitasking. iOS (as of version 4.x) and Android handle multitasking by putting applications in the background but not freeing up the memory used by the application. When events fire that would put the app in the background (in a multitasking OS), Windows Phone 7 dumps the application out of memory, and the developer can catch the event and save the state of the application. Then when an event is fired to bring the application into the foreground it effectively relaunches the app, this time firing an activated event instead of a launched event. This enables the developer to pass back in the state and get the user right back to where he was. This allows the application to be “multitasked” without persisting the application in memory.

What does this mean for you as a developer?

To save your application and last running page’s state dictionary when being tombstoned, all data in these dictionaries must be serializable.

You have two primary ways of storing this data on the device:

+   > The System.IO.IsolatedStorage namespace contains the IsolatedStorageSettings class, which contains an ApplicationSettings dictionary of key-value pairs. This can persist whether the app was tombstoned or closed.

+   > The Microsoft.Phone.Shell namespace contains the PhoneApplicationService.State dictionary. It works between activation and deactivations, but is removed from memory when the application closes.