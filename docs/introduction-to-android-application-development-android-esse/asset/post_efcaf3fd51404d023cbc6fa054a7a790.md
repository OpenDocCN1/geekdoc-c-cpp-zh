
## Mastery: Android SDK Tools

Android developers are fortunate to have many tools at their disposal to help facilitate the design and development of quality applications. Some of the Android SDK tools are integrated by default into Android Studio, or integrated with Eclipse after installing the ADT plugin, whereas other Android SDK tools must be used from the command-line. In this appendix, we walk through a number of the most important tools available for use with Android. Knowledge of SDK tools will help you develop Android applications faster and with fewer roadblocks.

**Note**

This appendix covers the existing tools available at the time of this writing. To see exactly which tools were used during the writing of this book, check out the book’s Introduction and read the section “Development Environments Used in This Book.”

The Android SDK tools are updated frequently. We have made every attempt to provide the latest steps for the latest tools. However, these steps and the user interfaces described in this appendix may change at any time. Please review the Android Development website (http://d.android.com/tools/help/index.html) and our book’s website (http://introductiontoandroid.blogspot.com) for the latest information.

## Using the Android Documentation

Although it is not a tool per se, the Android documentation is a key resource for Android developers. An HTML version of the Android documentation is provided in the docs/ subfolder of the Android SDK, and the documentation should always be your first stop when you encounter a problem. You can also access the latest help documentation online at the Android Developer website, http://developer.android.com/index.html (or http://d.android.com for short). The Android documentation is organized and searchable, and is divided into three main categories with several sections per category, as shown in Figure D.1:

- **Design:** This tab provides information about designing Android applications.
- **Up and running with material design:** This section provides an introduction to material design, with download links for designers and articles written by Google about material design.
- **Pure Android:** This section includes Android design best practices and training for helping you develop applications that deliver a high-quality user experience.
- **Resources:** This section includes links to material design resources such as layout templates, sticker sheets, icons, fonts, color palettes, and more.
- **Develop:** This tab provides information for developing Android applications.
- **Training:** The training section includes tutorials for using specific classes and provides code samples that you are free to use within your applications. The tutorials are listed in order of how one should proceed through the Android development learning process, and many important topics are discussed in depth. These trainings are an invaluable resource to Android developers.
- **API Guides:** This tab provides in-depth explanations of many Android topics, classes, or packages. Although related to the Training section, the API Guides provide a much deeper explanation of particular features of the Android API.
- **Reference:** This tab includes a searchable package and class index of all Android APIs provided as part of the Android SDK in a Javadoc-style format. You will spend most of your time on this tab, looking up Java class documentation, checking method parameters, and performing other similar tasks.
- **Tools:** The Tools tab is the definitive resource for learning about Android Studio and the SDK tools. Many of these tools are covered throughout this book and are usable from either their IDE or the command-line. One particular section of the Tools tab, the Tools Help section, is particularly useful for learning how to use both the SDK Tools and the Platform Tools. This is also where you download Android Studio and the SDK tools, available for Windows, Mac, and Linux.
- **Google Services:** This tab provides tutorials, code samples, and API guides for integrating Google services into your Android application, and will help you learn what you need to know about Google Play developer tools.
- **Samples:** This tab provides many sample applications categorized by topic, to help you learn exactly how to use particular APIs. You can browse the various sample projects, or you can download them to your system so that you can import them into your IDE and run them on your devices and emulators to see how important features have been implemented.
- **Preview:** This tab provides information about the current preview release of Android. Here, you will learn about features that are coming to the next version of Android, and how to get started with developing for these new APIs.
- **Distribute:** This tab provides information about distributing Android applications.
- **Google Play:** This tab provides an introduction to Google Play. Having a good understanding of Google Play is important before launching your application. This section provides an overview of Google Play and introduces the various opportunities and programs Google Play provides developers.
- **Essentials:** This tab provides in-depth explanations of the different quality guidelines developers should follow when building their applications. There is also a section dedicated to tools and resources—checklists, guidelines, generators, and more—that will help you make better applications.
- **Get Users:** The Get Users section teaches you what you need to know about user acquisition. Topics covered include creating a quality Play store listing, using ads, search, internationalization, and invites to grow, along with other content worth looking into for growing your user base.
- **Engage & Retain:** This tab covers techniques that go beyond getting users. Here, you will learn about techniques you can implement for keeping your users active with your application.
- **Earn:** This section covers the many different ways you can monetize your application. Monetization topics covered include discussions about freemium, premium, subscription, ad revenue, e-commerce, and other business models for generating income from your users.
- **Analyze:** The Analyze tab discusses topics to educate you on tracking and analytics. You will learn how proper tracking can be incorporated into your application, and you will also learn about how to use the data gathered for improving your applications.
- **Stories:** This section highlights some applications that have been successfully distributed within Google Play. Learning how others have achieved success is always helpful for understanding how those principles may be applied to your application.

Figure D.1 shows a screenshot of the Android SDK Reference tab of the website. Now is a good time to learn your way around the Android SDK documentation. First, check out the online documentation, and then try the local documentation.

> **Tip**
> Different features of the Android SDK are applicable to different versions of the platform. New APIs, classes, interfaces, and methods have been introduced over time. Therefore, each item in the documentation was tagged with the API level when it was first introduced. To see whether an item is available in a specific platform version, check its API level, usually listed along the right side of the documentation. You can also filter the documentation to a specific API level, so that it displays only the SDK features available for that platform version (see Figure D.1, left center).

![](img/931f28a06e14c31e8292242490ebd567_623_0.png)

Figure D.1 The Android Developer website.

Keep in mind that this book is designed to be a companion guide in your journey to mastering Android development. It covers Android fundamentals and tries to distill a lot of information into an easily digestible format to get you up and running quickly. It then provides you with a thorough understanding of what is available and feasible on the Android platform. It is not an exhaustive SDK reference, but rather a guide to best practices. You’ll need to become intimately familiar with the Android SDK Java class documentation in order to be successful at designing and developing Android applications in the long run.

## Leveraging the Android Emulator

Although we introduced the Android emulator as a core tool in Chapter 2, “Setting Up for Development,” it’s worth mentioning again. The Android emulator is probably the most powerful tool at a developer’s disposal, along with the Android SDK and Android Virtual Device Managers (which we also talked about fairly extensively in other chapters of this book). It is important for developers to learn to use the emulator and understand its limitations. The Android emulator is integrated with Android Studio. For more information about the emulator, please check out Appendix B, “Quick-Start: Android Emulator.” We suggest that you review that detailed appendix after you have looked over the other materials covered in this appendix.
