
On the Android platform, there is no distinction between native and third-party applications, thus helping to maintain healthy competition among application developers. All Android applications use the same APIs. Android applications have unprecedented access to the underlying hardware, allowing developers to write much more powerful applications. Applications can be extended or replaced altogether.

## Rich, Secure Application Integration

One of the Android platform's most compelling and innovative features is well-designed application integration. Android provides all the tools necessary to build a better “mousetrap,” if you will, by allowing developers to write applications that seamlessly leverage core functionality such as Web browsing, contact management, and messaging. Applications can also become content providers and share their data with each other in a secure fashion.

## No Costly Obstacles for Development

Android applications require none of the costly and time-intensive testing and certification programs that other platforms such as iOS do. To create Android applications, there is no cost whatsoever other than your time. All you need is a computer, an Android device, a good idea, and an understanding of Java.

If you want to publish applications within Google Play, a one-time, low-cost ($25) developer fee is required, but you may choose to publish your application in an app store that does not require a developer fee for publishing or you may host the application for download on your own.

## A “Free Market” for Applications

Android developers are free to choose any kind of revenue model they want. They can develop freeware, shareware, trial-ware or ad-driven applications, and paid applications. Android was designed to fundamentally change the rules about what kind of mobile applications could be developed. On mobile platforms preceding Android, developers faced many restrictions that had little to do with the application’s functionality or features such as:

- Store limitations on the number of competing applications of a given type
- Store limitations on pricing, revenue models, and royalties
- Operator unwillingness to provide applications for smaller demographics

With Android, developers can write and successfully publish any kind of application they want. Developers can tailor applications to small demographics, instead of just large-scale moneymaking markets often insisted on by mobile operators. Vertical market applications can be deployed to specific, targeted users.

Because developers have a variety of application distribution mechanisms to choose from, they can pick the methods that work for them instead of being forced to play by others' rules. Android developers can distribute their applications to users in a variety of ways:

- Google developed Google Play (formerly the Android Market), a generic Android application store with a revenue-sharing model. Google Play also has a Web store for browsing and buying apps online. Google Play also sells movies, music, and books, so your application will be in good company.
- Amazon Appstore for Android launched in 2011 with a lineup of exciting Android applications using its own billing and revenue-sharing models.
- Numerous other third-party application stores are available. Some are for niche markets; others cater to many different mobile platforms.
- Developers can come up with their own delivery and payment mechanisms, such as distributing from a website or within an enterprise.

Mobile operators and carriers are still free to develop their own application stores and enforce their own rules, but these will no longer be the only opportunities developers have to distribute their applications. Be sure to read any application store’s agreements carefully before distributing your applications on them.

## A Growing Platform

Early Android developers have had to deal with the typical roadblocks associated with a new platform: frequently revised SDKs, lack of good documentation, market uncertainties, and mobile operators and device manufacturers that have been extremely slow in rolling out new upgrades of Android, if ever. This means that Android developers often need to target several different SDK versions to reach all users. Luckily, the continuously evolving Android SDK tools have made this easier than ever, and now that Android is a well-established platform, many of these issues have been ironed out. The Android forum community is lively, friendly, and very supportive when it comes to helping one another over these bumps in the road.

Each new version of the Android SDK has provided a number of substantial improvements to the platform. In recent revisions, the Android platform has received some much-needed enhancements in terms of visual appeal, performance, and user experience. Popular types of devices such as smartwatches and TVs are now fully supported by the platform, in addition to new categories such as automobiles.

Although most of these upgrades and improvements were welcome and necessary, new SDK versions often cause some upheaval within the Android developer community. A number of published applications have required retesting and resubmission to Google Play to conform to new SDK requirements, which are rolled out to select Android devices in the field as a firmware upgrade, rendering older applications obsolete and sometimes unusable.

Although these pains are expected, and most developers have endured them, it’s important to remember that Android was a latecomer to the mobile marketplace compared to the iOS platform. The Apple App Store boasts many applications, but users demand these same applications on their Android devices. Few developers can afford to deploy exclusively to one platform or the other—they must support both.

## The Android Platform

Android is an operating system and a software platform upon which applications are developed. A core set of applications for everyday tasks, such as Web browsing and email, are included on Android devices.

As a product of the OHA's vision for a robust and open-source development environment for mobile, Android is a leading development platform. The platform was designed for the sole purpose of encouraging a free and open market that users might want to have and software developers might want to develop for. So far the platform has lived up to that potential.

### Android's Underlying Architecture

The Android platform is designed to be more fault tolerant than many of its predecessors. The device runs a Linux operating system upon which Android applications are executed in a secure fashion. Each Android application runs in its own Application Sandbox (see Figure 1.2). Android applications are managed code; therefore, they are much less likely to cause the device to crash, leading to fewer instances of device corruption (also called “bricking” the device, or rendering it useless).

#### The Linux Operating System

The Linux kernel handles core system services and acts as a hardware abstraction layer (HAL) between the physical hardware of the device and the Android software stack.

Some of the core functions the kernel handles include

- Enforcement of application permissions and security
- Low-level memory management
- Process management and threading
- The network stack
- Display, keypad input, camera, Wi-Fi, Flash memory, audio, binder interprocess communication (IPC), and power-management driver access

#### Android Runtime (ART)

Each Android application runs in a separate process, within its own Application Sandbox. The Android Runtime (ART) is the runtime successor of Dalvik. One of the main feature improvements introduced by ART is ahead-of-time compilation (AOT) rather than the just-in-time compilation (JIT) of Dalvik. With ART, applications are compiled during installation. The compiled files are stored on the device as an executable without requiring compilation prior to launching the application. On the other hand, Dalvik would compile application files prior to launching the application. ART was officially introduced in Android 5.0, and brings significant performance enhancements not previously available with Dalvik.
