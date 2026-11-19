
![](img/931f28a06e14c31e8292242490ebd567_370_0.png)

Figure 13.6 Using alternative resources for landscape orientation in the SimpleAltResources application.

# Retaining Data across Configuration Changes

An Activity can keep data around through these transitions by using the onRetainNonConfigurationInstance() method to save data and the getLastNonConfigurationInstance() method to restore this data after the transition. This functionality can be especially helpful when your Activity has a lot of setup or preloading to do. When using fragments, all you need to do is set the setRetainInstance() method to retain a Fragment instance across these changes.

# Handling Configuration Changes

In cases where your Activity does not need to reload alternative resources on a specific transition, you might want to consider having the Activity class handle the transition to avoid having your Activity restart. A camera application could use this technique to handle orientation changes without having to reinitialize the camera hardware internals, redisplay the viewfinder window, or redisplay the camera controls (the button controls simply rotate in place to the new orientation—very slick).

For an Activity class to handle its own configuration changes, your application must

- Update the `<activity>` tag in the Android manifest file for that specific Activity class to include the `android:configChanges` attribute. This attribute must specify the types of changes the Activity class handles itself.
- Implement the `onConfigurationChanged()` method of the Activity class to handle the specific changes (by type).

# Targeting Tablets and TVs

There has been tremendous growth in the types of devices supported by the Android platform. Whether we're talking tablets or TVs, there is something for everyone. These devices make for an exciting time for application developers. More devices mean more user groups and demographics are using the platform. These types of Android devices, however, pose some unique challenges for Android developers.

## Targeting Tablet Devices

Tablets come in a variety of sizes and default orientations from many different manufacturers and carriers. Luckily, from a developer's perspective, tablets can be considered just another Android device, provided that you haven't made any unfortunate development assumptions.

Android tablets run the same platform versions that traditional smartphones do—there is nothing special that they require. These days, most tablets run Android Jelly Bean and higher. Here are some tips for designing, developing, and publishing Android applications for tablet devices:

- **Design flexible user interfaces:** Regardless of what devices your applications are targeting, use flexible layout designs. Use RelativeLayout to organize your user interfaces. Use relative dimension values such as dp instead of specific values such as px. Use stretchable graphics such as Nine-Patch.
- **Take advantage of fragments:** Fragments make for much more flexible user interface navigation by decoupling screen functionality from specific activities.
- **Leverage alternative resources:** Provide alternative resources for various device's screen sizes and densities.
- **Screen orientation:** Tablets often default to landscape mode, but this is not always the case. Some tablets, especially smaller ones, use portrait defaults.
- **Input mode differentiators:** Tablets often rely solely on touchscreen input. Some configurations also have a few other physical buttons, but this is unusual because typical hardware buttons have moved to the touchscreen.
- **UI navigational differences:** Users hold and tap on tablets in a different fashion from the way they do on smartphones. In portrait and landscape modes, tablet screens are substantially wider than their smartphone equivalents. Applications such as games that rely on the user cradling the device in his or her hands like a traditional game controller may struggle with all the extra room on a tablet. The user's thumbs might easily reach or access the two halves of a smartphone screen, but cannot do the same on a tablet.
- **Feature support:** Certain hardware and software features are not usually available on tablets. For example, telephony is not always available. This has implications for unique device identifiers; many developers used to rely on the telephony identifier that may not be present on tablets. The point is, hardware differences can also lead to other, less obvious impacts.

# Targeting TV Devices

Android TV is another type of device that Android developers can target. Users can browse Google Play for compatible applications and download them much as they would to other Android devices.

In order to develop Android TV applications, developers use the Android SDK as well as the add-on for Android TV, which can be downloaded using the Android SDK Manager.

Android TV applications have a similar structure to smartphone and tablet applications, although there are some subtle differences between targeting Android TV devices and targeting smartphones and tablets. Let's look at some development tips for targeting Android TV devices:

- Screen density and resolution: Android TV applications should target resolutions of 1920 x 1080 pixels and allow the system to automatically resize the resources for you if your user should have a TV with a lower resolution.
- Screen orientation: Android TV devices need only landscape-oriented layouts.
- Overscan margins: Screen clipping can occur on Android TVs due to overscan. If you are using the v17 Leanback support classes, you have nothing to worry about; however, if you are not using those classes, be sure to define a 10% margin for your layouts so your screen elements are not affected by overscan clipping.
- Not pixel perfect: One caveat regarding Android TV development is not to rely on the exact number of pixels on the screen. Televisions don't always expose every single pixel. Therefore, your screen designs should be flexible enough to accommodate small adjustments when you've had a chance to test your applications on real Android TV devices.
- Input mode limitations: Unlike tablets or smartphones, Android TV devices are not within arm's reach and do not have touchscreens. This means no gestures, no multitouch, and so on. Android TV interface uses a directional pad remote (or D-pad)—that is, arrow keys for up, down, left, and right along with a select button. Some configurations also have a game controller.
- UI navigational differences: The input type limitations with Android TV devices may mean you need to make some changes to your application's screen navigation. Users can't easily skip over focusable items on the screen. For instance, if your UI has a row of items, with the two most common on the far left and far right for convenient access with thumb clicks, these items may be inconveniently separated for the average Android TV user.
- Android manifest file settings: A number of Android manifest file settings should be configured appropriately for the Android TV. Review the Android TV training for details: http://d.android.com/training/tv/start/start.html.
- Google Play filters: Google Play uses Android manifest file settings to filter applications and provide them to the appropriate devices. Certain features, such as those defined using the `<uses-feature>` tag, may exclude your application from Android TV devices. If you have built a game, you should set the `android:isGame` attribute of the `<application>` tag in your manifest file so your app will be listed in the games section. One example of this is when applications require features such as touchscreen, camera, and telephony. For a complete list of features supported and unsupported by the Android TV, see “Handling TV Hardware”: `http://d.android.com/training/tv/start/hardware.html`.
- Feature support: Certain hardware and software features (sensors, cameras, telephony, and so on) are not available on Android TV devices.

> Tip
> For more information on developing for Android TV devices, see the Android TV Android Developers Guide at https://developers.google.com/tv/android/.

# Extending Your Application to Watches and Cars

With Android Wear and Android Auto being specialized versions of Android—Wear for running on watches, and Auto for running on dashboard console devices—there are many application compatibility differences when comparing a Wear or Auto application to one for smartphones, tablets, and TVs, or when comparing a Wear application to an Auto application.

Wear and Auto applications are designed to act as an extension to a handheld device—a smartphone or tablet. Integration with Wear may be performed with an application extension that gets installed on the Wear device. The extension is packaged with your handheld application and installed at the same time the handheld application installs. Integration also may not have an application extension to be installed on the Wear device; instead, the handheld device relays messages that are displayed on the screen of the Wear device in the form of a Notification using the NotificationCompat class.

There are minimal compatibility issues when your handheld application is only used to relay notifications for display on the Wear device; if those notifications contain icon images, resolution may need to be considered, but you must ensure the APIs used on the handheld remain compatible with the Android Wear API version paired with the handheld.

On the other hand, if the Wear integration requires a separate Wear application to be installed on the Wear device itself, you are now challenged with ensuring application compatibility across Wear devices, so things like layouts or device configurations are now more of an issue to contend with—in addition to compatibility issues you must maintain across handheld devices such as smartphones and tablets. The good news is that there are very few Android Wear devices on the market as of this writing, but this is surely going to change as more manufacturers move into the wearable device market.
