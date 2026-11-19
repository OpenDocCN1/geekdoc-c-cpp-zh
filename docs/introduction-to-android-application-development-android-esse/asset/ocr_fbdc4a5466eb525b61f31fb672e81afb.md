+   In-app products (pay for specific content, such as a wallpapers, a Sword of Smiting, or a new level pack)

+   Subscription billing (payments recurring on a schedule, often seen with productivity and service applications)

+   Outside billing and membership supplementation (access to content such as premium TV for current paying subscribers)

Applications can use multiple types of billing, depending on which marketplaces and billing APIs they use. No specific billing APIs are built into the Android framework. With Android in general, third parties can provide billing methods or APIs, so technically the sky’s the limit. There is an optional Google Play In-app Billing API add-on for use with Google Play (and only Google Play). Google Play provides support for accepting various payment methods for Google Play, including credit cards, PayPal, direct carrier billing, gift cards, and Google Play balance values.

When designing your Android applications, consider the functional areas where billing can come into play and factor this into your design. Consider the transactional integrity of specific workflow areas of the application for which the user can be charged. For example, if your application has the capability to deliver data to the device, make sure this process is transactional in nature so that if you decide to charge for this feature, you can drop in the billing code, and when the user pays, the delivery occurs or the entire transaction is rolled back.

Note You will learn more about the different methods currently available to market your application in Chapter 22, “Distributing Your Applications.”

# Following the Android Application Quality Guidelines

Users’ expectations of application quality rise with every new iteration of Android. Luckily, Google has invested a great deal of effort researching what a quality application is like, its employees have designed quite a few quality applications themselves, and the best part is that they have designed a set of standards that you can use to measure your application’s quality. There are six quality guidelines recommended in the Android documentation that you should seriously consider:

+   Core app quality: Core app quality guidelines are the most basic standards that all of your applications should follow, and they should also be validated on each and every device that you plan on targeting. The core app quality guidelines include criteria for how to assess your application’s visual design and user interaction, criteria for functional behavior, criteria for stability and performance criteria, and