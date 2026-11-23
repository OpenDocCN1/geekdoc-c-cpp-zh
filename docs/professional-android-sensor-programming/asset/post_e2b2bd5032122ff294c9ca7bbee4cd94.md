
This book describes how to program apps that process information from the following sensor types:

- **Location sensors:** Determine a device's location using a variety of sensors including GPS.
- **Physical sensors:** Detect device-specific properties such as orientation, acceleration, and rotation and environmental properties such as light, magnetic field, and barometric pressure.
- **NFC scanner:** Detects near field communication (NFC) tags and shares data with other NFC-enabled Android devices.
- **Camera:** Collects visual images.
- **Microphone:** Records audio.
- **Speech recognition:** Converts audio to text using a combination of recorded audio from the microphone and recognition algorithms.
- **External sensors:** Any sensor connected using the Android Open Accessory (AOA) mechanism.

## Selecting Sensing Tasks

Understanding how the sensors work helps you know which of your app's tasks can benefit from sensor-related input. It also helps you interpret the sensors' performance under various conditions and know their limitations. For example:

- **Location:** Knowing how various location sensors work, as described in Chapter 1, may lead you to expect poor accuracy while a device is indoors.
- **Physical sensors:** Knowing information about what the physical sensors measure, as discussed in Chapter 5, can help you understand what inferences an app can reasonably make with the sensor output.

## Using API Boilerplate

In any app, acquiring sensor data requires similar code. Each kind of data requires different boilerplate. In many cases, it is not trivial to initialize the API and acquire the data. This book provides code examples and libraries to help make it easier to implement. Some examples of the difficulties involved in using the APIs include:

- **Camera:** Before an app can analyze an image, it must acquire the image from the camera. However, using a device's camera requires handling device rotation, hardware constraints, and using the Camera and View objects properly. Chapters 12 and 13 describe abstract classes that handle these details.
- **NFC:** Using NFC involves understanding the various steps needed to read and write NFC tags and what data to put in them. Chapter 11 explains a complete code example that is easy to adapt.

## Collecting Sensor Data

Once an app can initialize and acquire sensor data, it then needs to utilize the APIs to collect the data while the app is running. Data can be collected in different ways depending on how an app uses it. This book describes different ways to collect data for various tasks. Some examples include:

- Location: Location tracking is a common use of location sensors. Some apps need to persistently track location while an app performs other tasks. Chapter 3 describes several approaches for implementing location tracking reliably.
- Speech recognition: To acquire speech recognition results an app needs to have other components besides actually running the speech recognizer. An app also needs to allow the user to activate speech and mediate turn taking between when the user can speak and when the app is listening. Part 4 describes all the necessary software components you need to implement complete voice commands.

## Interpreting Sensor Data

After an app has collected some sensor data, it then needs to analyze the data to achieve a desired effect. Each sensor requires different analysis algorithms. Some examples include:

- Physical sensors: Interpreting data from physical sensors involves calculations to convert raw data into usable values and algorithms to help detect changes and ignore noise. Part 2 describes how.
- Camera: Processing images from the camera involves setting up an image-processing pipeline. An app must reduce the large image that the camera collects to a manageable size that would otherwise be too large to fit in memory or too slow to process. Then the app needs to transform the collected image in various ways to detect something within it.
- Microphone: Analyzing audio recordings involves signal-processing algorithms. Chapter 14 describes algorithms for volume detection and frequency estimation.
- Speech recognition: Executing voice commands involves matching what the user said with command words using text search methods. Chapter 17 describes methods to improve matching success.

## Applications in This Book

This book presents applications that utilize sensors for specific purposes. The applications provide practical code components that solve common problems.

Some example applications in this book include:

- Chapter 3: Using a database and a `BroadcastReceiver` to implement persistent, reliable location tracking.
- Chapter 4: Using a service to implement an efficient proximity alert that conserves battery life.
- Chapter 7: Using various physical sensors to determine if the device is face up or face down.
- Chapter 7: Using the rotation vector sensor to implement features needed for an augmented reality app.
- Chapter 8: Using the acceleration sensors to detect movement.
- Chapter 9: Using the barometer to detect altitude.
- Chapter 10: Using AOA to collect data from an external temperature sensor.
- Chapter 11: Using NFC tags with custom data to track inventory.
- Chapter 13: Using the camera to detect the Android logo.
- Chapter 14: Using the microphone to implement a clapper by detecting loud noises and a singing tone.
- Chapters 17 and 18: Using speech recognition and Text-to-Speech to implement voice commands that query and manipulate data in a food database.

## ADVANCED ANDROID PROGRAMMING

This book is for developers familiar with programming for Android. It assumes you understand basic Android concepts like Activities and Intents but may have not used the sensor-related APIs. It also assumes you understand some math concepts and fully explains any physics concepts you need to know.

Additionally, this book focuses on programming sensors. This focus allows sufficient space to fully describe how to process each kind of data and go beyond explaining simple uses of the APIs.

Beyond sensor programming, this book describes techniques that are applicable in any app: For example, the chapters in this book show you how to use BroadcastReceivers, Services, AsyncTasks, and databases to various tasks.

## START SENSING!

Apps can utilize sensors to create amazing features that are unique and save a user's time. Android's sensing capabilities will only improve over time and continue to be an important component in many apps. This book arms you with the knowledge and code you need to use these capabilities to create great apps.

## ANDROID SENSING PLAYGROUND APP

This book comes with an app called Android Sensing Playground. The app enables you to execute most of the applications and example code from this book and also utilize "playgrounds" which allow you to observe the relevant APIs working under various parameter settings.

Download the app from Google Play here: https://play.google.com/store/apps/details?id=root.gast.playground.

## GREAT ANDROID SENSING TOOLKIT (GAST)

The code in this book is part of an open source project called Great Android Sensing Toolkit (GAST). The latest updates and code are available on Github at the following link: https://github.com/gast-lib.

## SOURCE CODE

As you work through the examples in this book, you may choose either to type in all the code manually, or to use the source code files that accompany the book. All the source code used in this book is available for download at www.wrox.com. When at the site, simply locate the book's title (use the Search box or one of the title lists) and click the Download Code link on the book's detail page to obtain all the source code for the book. Code that is included on the website is highlighted by the following icon:

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_32_0.png)

Listings include the filename in the title. If it is just a code snippet, you'll find the filename in a code note such as this:

```
code snippet filename
```

> Because many books have similar titles, you may find it easiest to search by ISBN; this book's ISBN is 978-1-118-18348-9

Once you download the code, just decompress it with your favorite compression tool. Alternately, you can go to the main Wrox code download page at www.wrox.com/dynamic/books/download.aspx to see the code available for this book and all other Wrox books.

## CONVENTIONS

To help you get the most from the text and keep track of what's happening, we've used a number of conventions throughout the book.

> Warnings hold important, not-to-be-forgotten information that is directly relevant to the surrounding text.

> Notes indicate notes, tips, hints, tricks, and asides to the current discussion.

## TRY THIS

The Try This sections throughout the book highlight how you can use the book's app to learn about the concepts being discussed.
