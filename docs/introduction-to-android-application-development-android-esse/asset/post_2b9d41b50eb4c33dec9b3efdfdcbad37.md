
throughout this book using practical examples. However, we need to give you a “heads up” about some of these topics now because we begin to touch on them in the next chapter when we cover configuring the Android manifest file for your application.

One application component we have briefly discussed is the service. An Android Service (android.app.Service) can be thought of as a developer-created component that has no user interface of its own. An Android Service can be one of two things, or both. It can be used to perform lengthy operations that may go beyond the scope of a single Activity. Additionally, a Service can be the server of a client/server for providing functionality through remote invocation via interprocess communication (IPC). Although often used to control long-running server operations, the processing could be whatever the developer wants. Any Service classes exposed by an Android application must be registered in the Android manifest file.

You can use services for different purposes. Generally, you use a Service when no input is required from the user. Here are some circumstances in which you might want to implement or use an Android Service:

- A weather, email, or social network app might implement a service to routinely check for updates on the network. (Note: There are other implementations for polling, but this is a common use of services.)
- A game might create a service to download and process the content for the next level before the user actually needs it.
- A photo or media app that keeps its data in sync online might implement a service to package and upload new content in the background when the device is idle.
- A video-editing app might offload heavy processing to a queue on its service in order to avoid affecting overall system performance for nonessential tasks.
- A news application might implement a service to “preload” content by downloading news stories before the user launches the application, to improve performance and responsiveness.

A good rule of thumb is that if the task requires the use of a worker thread, if it might affect application responsiveness and performance, and it is not time sensitive to the application, consider implementing a Service to handle the task outside the main application and any individual activity lifecycles.

> Tip
>
> In addition to deferring certain tasks with services, Android 5.0 Lollipop introduced the new JobScheduler API which allows you to schedule a Service to execute when certain conditions are met.

## Receiving and Broadcasting Intents

Intents serve yet another purpose. You can broadcast an Intent (via a call to the sendBroadcast() method of the Context class) to the Android system at large, allowing any interested application (called a BroadcastReceiver) to receive that broadcast and act upon it. Your application might send off as well as listen for Intent broadcasts. Broadcasts are generally used to inform the system that something interesting has happened. For example, a commonly listened-for broadcast Intent is ACTION_BATTERY_LOW, which is broadcast as a warning when the battery is low. If your application has a battery-hogging service of some kind, or might lose data in the event of an abrupt shutdown, it might want to listen for this kind of broadcast and act accordingly. There are also broadcast events for other interesting system events, such as SD-card state changes, applications being installed or removed, and the wallpaper being changed. Your application can also share information using this same broadcast mechanism. For example, an email application might broadcast an Intent whenever a new email arrives so that other applications (such as spam filters or antivirus apps) that might be interested in this type of event can react to it.

## Summary

We have tried to strike a balance between providing a thorough reference and overwhelming you with details you won't need to know when developing a typical Android application. We have focused on the details you need to know to move forward with developing Android applications and to understand every example provided within this book.

The Activity class is the core building block of any Android application. Each Activity performs a specific task within the application. Each Activity is responsible for managing its own resources and data through a series of lifecycle callbacks. Meanwhile, you can break your Activity class into functional components using the Fragment class. This allows more than one Activity to display similar components of a screen without duplicating code across multiple Activity classes. The transition from one Activity to the next is achieved through the Intent mechanism. An Intent object acts as an asynchronous message that the Android operating system processes and responds to by launching the appropriate Activity or Service. You can also use Intent objects to broadcast system-wide events to any interested applications listening.

## Quiz Questions

- 1. Which class does the Activity class extend?
- 2. What is the method for retrieving the application Context discussed in this chapter?
- 3. What is the method for retrieving application resources discussed in this chapter?
- 4. What is the method for accessing application preferences discussed in this chapter?
- 5. What is the method for retrieving application assets discussed in this chapter?
- 6. What is another name for the Activity stack?
- 7. What is the method for saving the Activity state discussed in this chapter?
- 8. What is the method for broadcasting an Intent discussed in this chapter?

## Exercises

- 1. For each of the Activity callback methods, describe the method’s overall purpose during the Activity lifecycle.
- 2. Using the online documentation, determine the method names responsible for the lifecycle of a Fragment.
- 3. Create a list of ten Activity action intents using the online documentation, where an Activity is the target component of the Intent action.
- 4. Using the online documentation, determine the method names responsible for the lifecycle of a Service.

## References and More Information

- Android SDK Reference regarding the application Context class: http://d.android.com/reference/android/content/Context.html
- Android SDK Reference regarding the Activity class: http://d.android.com/reference/android/app/Activity.html
- Android SDK Reference regarding the Fragment class: http://d.android.com/reference/android/app/Fragment.html
- Android API Guides: “Fragments”: http://d.android.com/guide/components/fragments.html
- Android Tools: Support Library: http://d.android.com/tools/support-library/index.html
- Android API Guides: “Intents and Intent Filters”: http://d.android.com/guide/components/intents-filters.html
- Android SDK Reference regarding the JobScheduler class: http://d.android.com/reference/android/app/job/JobScheduler.html

## Defining the Manifest

Android projects use a special configuration file called the Android manifest file to determine application settings, such as the application name and version, as well as what permissions the application requires to run and what application components it is composed of. In this chapter, you explore the Android manifest file in detail and learn how applications use it to define and describe application behavior.

## Configuring Android Applications Using the Android Manifest File

The Android application manifest file is a specially constructed XML file that must accompany each Android application. This file contains important information about the application’s identity. Here, you define the application’s name and version information as well as what application components the application relies on, what permissions the application requires to run, and other application configuration information.

The Android manifest file is named AndroidManifest.xml. The easiest way to find this file is by making the 1: Project tab the Active Tool Window of Android Studio and then selecting the Android tab from the drop down list (see Figure 5.1 left), so that the app folder is shown as the root for navigating your project structure. You should see a manifests folder inside the app folder that includes the AndroidManifest.xml file (see Figure 5.1, right).

The information in this file is used by the Android system to

- Install and upgrade the application package
- Display the application details to users, such as the application name, description, and icon
- Specify application system requirements, including which Android SDKs are supported, what device configurations are required (for example, D-pad navigation), and which platform features the application relies on (for example, multitouch capabilities)
- Specify what features are required by the application for app store–filtering purposes
- Register application activities and when they should be launched
