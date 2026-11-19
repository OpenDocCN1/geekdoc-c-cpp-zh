
From an update perspective, you need to consider what conditions necessitate an update in the field. For example, do you draw the line at crashes or feature requests? You also want to consider the frequency with which you deploy updates—you need to schedule updates so that they come up frequently enough to be truly useful, but not so often that users are constantly updating their application.

> Tip
> You should build application content updates into the application functionality as a feature (often network driven) as opposed to necessitating an over-the-air actual application update. By enabling your applications to retrieve fresh content on the fly, you keep your users happy longer and applications stay relevant.

When considering upgrades, decide the manner in which you will migrate users from one version of your application to the next. Will you leverage the Android Backup Service features so that your users can transition seamlessly from one device to the next, or will you provide your own backup solution? Consider how you will inform users of existing applications that a major new version is available.

> Tip
> Google provides a service known as the Android Backup Service that allows developers to make user application data persistent in the cloud for easy restoration. This service is used for storing application data and settings and is not meant to be a database back end for your application. To learn more about the Android Backup Service, see http://d.android.com/google/backup/index.html.

## Leveraging Android Tools for Application Design

The Android SDK and developer community provide a number of useful tools and resources for application design. You might want to leverage the following tools during this phase of your development project:

- The Android Studio Layout Editor is a good place to start for rapid proof of concept. You can find out more about the Layout Editor here: http://d.android.com/sdk/installing/studio-layout.html.
- Use the Android emulator before you have specific devices. You can use different AVD configurations to simulate different device configurations and platform versions.
- The Android Device Monitor tool is very useful for memory profiling.
- The Hierarchy Viewer in Pixel Perfect mode enables accurate user interface design. Along with lint, it can also be used to optimize your layout designs.
- The Draw Nine-Patch tool can create stretchable graphics for mobile use.
- The uiautomatorviewer tool can help you determine how your user interface is actually structured.
- Real devices are your most important tool. Use real devices for feasibility research and application proof-of-concept work whenever possible. Do not design solely using the emulator. The Developer Options within the Settings application are useful tools for developing and debugging on actual hardware.
- The technical specifications for specific devices, often available from manufacturers and carriers, can be invaluable for determining the configuration details of target devices.

## Avoiding Silly Mistakes in Android Application Design

Last but not least, here is a list of some of the silly mistakes Android designers should do their best to avoid:

- Designing or developing for months without performing feasibility testing on the device (basically “waterfall testing”)
- Designing for a single device, platform, language, or hardware configuration
- Designing as if your device has a large amount of storage and processing power and is always plugged into a power source
- Developing for the wrong version of the Android SDK (verify the device SDK version)
- Trying to adapt applications to smaller screens after the fact by having the device “scale”
- Deploying oversize graphics and media assets with an application instead of sizing them appropriately

## Best Practices in Delivering Quality Android Applications

Developing applications for Android is not that different from traditional desktop development. However, developers might find developing Android applications more restrictive and, especially, resource constrained because mobile devices are not yet as powerful as desktop machines. Again, let’s start with these best practices or “rules” for Android application development:

- Test assumptions regarding feasibility early and often on the target devices.
- Keep application size as small and efficient as possible.
- Choose efficient data structures and algorithms appropriate to Android devices with constrained resources.
- Exercise prudent memory management.
- Assume that devices are running primarily on battery power.

## Designing a Development Process That Works for Android Development

A successful project's backbone is a good software process. It ensures standards and good communication, and it reduces risks. We talked about the overall Android development process in Chapter 18, “Learning the Development Workflow.” Again, here are a few general tips for successful Android development processes:

- Use an iterative development process.
- Use a regular, reproducible build process with adequate versioning.
- Communicate scope changes to all parties—changes often affect testing most of all.

## Testing the Feasibility of Your Application Early and Often

It cannot be said enough: you must test developer assumptions on real devices. There is nothing worse than designing and developing an application for a few months only to find that it needs serious redesign to work on an actual device. Just because your application works on the emulator does not, in any way, guarantee that it will run properly on the device. Some functional areas to examine carefully for feasibility include

- Functionality that interacts with peripherals and device hardware
- Network speed and latency
- Memory footprint and usage
- Algorithm efficiency
- User interface suitability for different screen sizes, resolutions, and form factors
- Device input method assumptions
- File size and storage usage

We know, we sound like a broken record—but, truly, we’ve seen this mistake of inadequate feasibility testing made over and over again. Projects are especially vulnerable to this when target devices aren’t yet available. What happens is that engineers are forced closer to the waterfall method of software development with a big, bad surprise that comes after weeks or months of development on some vanilla-style emulator.

We don’t need to explain again why waterfall approaches are dangerous, do we? You can never be too cautious about this stuff. Think of this as the preflight safety speech of Android software development.

## Using Coding Standards, Reviews, and Unit Tests to Improve Code Quality

Developers who spend the time and effort necessary to develop efficient Android applications are rewarded by their users. The following list is representative of some of the efforts you can make:

- Centralizing core features in shared Java packages. (If you have shared C or C++ libraries, consider using the Android NDK.)
- Developing for compatible versions of the Android SDK (know your target devices).
- Using the right level of optimization, including coding with RenderScript or using the NDK, where appropriate.
- Using built-in controls and widgets appropriate to the application, customizing only where needed.

You can use system services to determine important device characteristics (screen type, language, date, time, input methods, available hardware, and so on). If you make any changes to system settings from within your application, be sure to change the settings back when your application exits or pauses, if appropriate.

## Defining Coding Standards

Developing a set of well-communicated coding standards for the development team can help drive home some of the important requirements of Android applications. Some standards might include

- Implementing robust error handling as well as handling exceptions gracefully.
- Moving lengthy, process-intensive, or blocking operations off the main UI thread.
- Avoiding creating unnecessary objects while running critical sections of code.
- Releasing objects and resources you aren’t actively using.
- Practicing prudent memory management. Memory leaks can render your application useless.
- Using resources appropriately for future localization. Don’t hard-code strings and other assets in code or layout files.
- Avoiding obfuscation in the code itself unless you’re doing so for a specific reason (such as using the Google Play Licensing service). Comments are worthwhile. However, you should consider obfuscation later in the development process to protect against software piracy using built-in ProGuard support.
- Considering the use of standard document generation tools such as javadoc.
- Instituting and enforcing naming conventions—in code and in database schema design.
