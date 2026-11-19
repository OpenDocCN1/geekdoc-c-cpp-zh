
- Use recursion with care; these functional areas should be code reviewed and performance tested.

- Keep application state at all times. The Android Activity back stack makes this work well, but you should take extra care to go above and beyond.

- Save your state using appropriate lifecycle callbacks, and assume that your application will be suspended or stopped at any moment. If your application is suspended or closed, you cannot expect a user to verify anything (click a button and so on). If your application resumes gracefully, your users will be grateful.

- Start up fast and resume fast. You cannot afford to have the user twiddling thumbs waiting for your application to start. Instead, you need to strike a delicate balance between preloading and on-demand data because your application might be suspended (or closed) with no notice.

- During long operations, keep users informed by using progress bars. Consider offloading heavy processing to a server instead of performing these operations on the device because they might drain battery life beyond the limits users are willing to accept.

- Ensure that long operations are likely to succeed before embarking on them. For example, if your application downloads large files, check for network connectivity, file size, and available space before attempting the download.

- Minimize the use of local storage because most devices have very limited amounts. Use external storage only when appropriate because some devices do not have external storage available. Be aware that SD cards (the most common external storage option) can be ejected and swapped; your application should handle this gracefully.

- Understand that data calls to content providers and across the AIDL barrier come at a cost to performance, so make these calls judiciously.

- Verify that your application resource consumption model matches your target audience. Gamers might anticipate shorter battery life on graphics-intensive games, but productivity or fitness applications should not drain the battery unnecessarily and should be lightweight for people “on the go” who do not always have their device charging.

### Tip

Written by the Google Android team, the Android Developers Blog (http://android-developers.blogspot.com) is a fantastic resource. This blog provides detailed insight into the Android platform, often covering topics not discussed in the Android platform documentation. Here, you can find tips, tricks, best practices, and shortcuts on relevant Android development topics. Savvy Android developers visit this blog regularly and incorporate these practices and tips into their projects. Keep in mind that Google’s Android Developer guys and gals are often focused on educating the rest of us about the latest API-level features; their techniques and advice may not always be suitable for implementation with older target platforms.

## Designing Secure Android Applications

Many Android applications integrate with core applications such as the Phone, Camera, Location-Based Services, and Contacts. Make sure you take all the precautions necessary to secure and protect private user data such as names, locations, and contact information used by your application. This includes safeguarding personal user data on application servers and during network transmission.

![](img/931f28a06e14c31e8292242490ebd567_488_0.png)

**Tip** If your application accesses, uses, or transmits private data, especially usernames, passwords, or contact information, it's a good idea to include an End User License Agreement (EULA) and a privacy policy with your application. Also keep in mind that privacy laws vary by country.

## Handling Private Data

To begin with, limit the private or sensitive data your application stores as much as possible. Don't store this information in plain text, and don't transmit it over the network without safeguards. Do not try to work around any security mechanisms imposed by the Android framework. Store private user data in private application files, which are private to the application, and not in shared parts of the operating system. Do not expose application data in content providers without enforcing appropriate permissions on other applications. Use the encryption classes available in the Android framework when necessary. Consider using SQLCipher, an encrypted version of SQLite, where appropriate. SQLCipher is not built into Android, but you may download and configure this for inclusion in your application. To learn more about SQLCipher, see https://guardianproject.info/code/sqlcipher.

## Transmitting Private Data

The same cautions about handling private data should apply to any remote network data storage (such as application servers or cloud storage) and network transmission. Make sure any servers or services that your application relies on are properly secured against identity or data theft and invasion of privacy. Treat any servers your application uses like any other part of the application: test these areas thoroughly. Any private data transmitted should be secured using typical security mechanisms such as SSL. The same rules apply when enabling your application for backups using services such as Android Backup Service or Auto Backup for Apps.

## Designing Android Applications for Maximum Profit

For billing and revenue generation, Android applications generally fall into one or more of the following categories:

- Free applications (including those with advertising revenue)

- Single payment (pay once)

- In-app products (pay for specific content, such as a wallpapers, a Sword of Smiting, or a new level pack)

- Subscription billing (payments recurring on a schedule, often seen with productivity and service applications)

- Outside billing and membership supplementation (access to content such as premium TV for current paying subscribers)

Applications can use multiple types of billing, depending on which marketplaces and billing APIs they use. No specific billing APIs are built into the Android framework. With Android in general, third parties can provide billing methods or APIs, so technically the sky’s the limit. There is an optional Google Play In-app Billing API add-on for use with Google Play (and only Google Play). Google Play provides support for accepting various payment methods for Google Play, including credit cards, PayPal, direct carrier billing, gift cards, and Google Play balance values.

When designing your Android applications, consider the functional areas where billing can come into play and factor this into your design. Consider the transactional integrity of specific workflow areas of the application for which the user can be charged. For example, if your application has the capability to deliver data to the device, make sure this process is transactional in nature so that if you decide to charge for this feature, you can drop in the billing code, and when the user pays, the delivery occurs or the entire transaction is rolled back.

**Note** You will learn more about the different methods currently available to market your application in Chapter 22, “Distributing Your Applications.”

## Following the Android Application Quality Guidelines

Users’ expectations of application quality rise with every new iteration of Android. Luckily, Google has invested a great deal of effort researching what a quality application is like, its employees have designed quite a few quality applications themselves, and the best part is that they have designed a set of standards that you can use to measure your application’s quality. There are six quality guidelines recommended in the Android documentation that you should seriously consider:

- Core app quality: Core app quality guidelines are the most basic standards that all of your applications should follow, and they should also be validated on each and every device that you plan on targeting. The core app quality guidelines include criteria for how to assess your application’s visual design and user interaction, criteria for functional behavior, criteria for stability and performance criteria, and
