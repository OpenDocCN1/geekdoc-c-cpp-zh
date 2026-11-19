
## Exercises

- 1. Read through the Testing section within the Tools documentation, at the following URL: http://d.android.com/tools/testing/index.html.

- 2. Using the PasswordMatcher project, determine how to run the tests from the command-line and provide the command for doing so.

- 3. Add an additional test method to the PasswordMatcherTest class that uses a method from the ViewAsserts class to determine if each of the views of the PasswordMatcherActivity is on the screen. Write the method and make sure the test passes.

## References and More Information

Android Tools."Testing":
http://d.android.com/tools/testing/index.html
Android Tools."Android Testing Tools":
http://d.android.com/tools/testing/testing-tools.html
Android Tools."monkeyrunner":
http://d.android.com/tools/help/monkeyrunner_concepts.html
Android Tools."UI/Application Exerciser Monkey":
http://d.android.com/tools/help/monkey.html
Android Training."Automating User Interface Tests":
http://d.android.com/training/testing/ui-testing/index.html
Android Reference."AndroidJUnitRunner":
http://d.android.com/reference/android/support/test/runner/AndroidJUnitRunner.html
Android Reference."android.support.test.espresso":
http://d.android.com/reference/android/support/test/espresso/package-summary.html
Android Reference."UiAutomation":
http://d.android.com/reference/android/app/UiAutomation.html
Wikipedia on software testing:
http://en.wikipedia.org/wiki/Software_testing

## Distributing Your Applications

After you've developed and tested your application, the next logical step is to publish it so that other people can enjoy it. You might even want to make some money. A variety of distribution opportunities are available to Android application developers. Many developers choose to sell their applications through mobile marketplaces such as Google Play. Others develop their own distribution mechanisms; for example, they might sell their applications from a website. You may even want to have fine-grained control over who can install your application using features found within the Google Play Developer Console. Regardless, developers should consider which distribution options they plan to use during the application design and development process because some distribution choices might require code changes or impose restrictions on content.

## Choosing the Right Distribution Model

The application distribution methods you choose to employ depend on your goals and target users. Here are some questions you should ask yourself:

- Is your application ready for prime time, or are you considering a beta period to iron out the kinks?
- Are you trying to reach the broadest audience, or have you developed a vertical market application? Determine who your users are, which devices they are using, and their preferred methods for seeking out and downloading applications.
- How will you price your application? Is it freeware or shareware? Are the payment models (single payment versus subscription model versus ad-driven revenue) you require available on the distribution mechanisms you want to leverage?
- Where do you plan to distribute? Verify that any application markets you plan to use are capable of distributing within given countries or regions.
- Are you willing to share a portion of your profits? Distribution mechanisms such as Google Play take a percentage of each sale in exchange for hosting your application and distributing and collecting application revenue on your behalf.
- Do you require complete control over the distribution process, or are you willing to work within the boundaries and requirements imposed by third-party marketplaces? This might require compliance with further license agreements and terms.
- If you plan to distribute yourself, how will you do so? You might need to develop more services to manage users, deploy applications, and collect payments. If so, how will you protect user data? With what trade laws must you comply?
- Have you considered creating a free trial version of your application? If the distribution system under consideration has a return policy, consider the ramifications. You need to ensure that your application has safeguards to minimize the number of users who buy your app, use it, and return it for a full refund. For example, a game might include safeguards such as a free trial version and a full-scale version with more game levels than could possibly be completed within the refundable time period.

## Protecting Your Intellectual Property

You’ve spent time, money, and effort to build a valuable Android application. Now you want to distribute it, but perhaps you are concerned about reverse engineering of trade secrets and software piracy. As technology rapidly advances, it’s impossible to perfectly protect against either.

If you’ve accustomed to developing Java applications, you might be familiar with code obfuscation tools. These are designed to strip easy-to-read information from compiled Java byte codes, making the decompiled application more difficult to understand and reverse engineer. Some tools, such as ProGuard (http://proguard.sourceforge.net), support Android applications because they can run after the .jar file is created and before it’s converted to the final package file used with Android. ProGuard support is built into Android projects created with Android Studio.

Google Play also supports a licensing service called Google Play Licensing. The License Verification Library (LVL), for use within your application, performs the license verification between your app and the licensing service. This is available as an SDK developer tool but works on Android API Level 3 and higher. It applies to any application distributed through Google Play, both free and purchased. It requires application support—code additions—to be fully utilized, and you should seriously consider obfuscating your code if you use it. The service’s primary purpose is to verify that a paid application installed on a device was properly purchased by the user, and in the case of a free application, it is used to request the expansion files associated with your free application. You can find out more about app licensing at the Android Developer website, http://d.android.com/google/play/licensing/index.html.

You may also be concerned about rogue applications impersonating your brand or committing trademark and/or copyright infringement. Google has many mechanisms set up for reporting infringements, so if this does occur, you should report those infringements to protect your brand. In addition to using the mechanisms Google provides for reporting infringements, you may also need to consult with legal counsel.

## Following the Policies of Google Play

When you publish your application to Google Play, you must agree to certain policies that Google enforces. One of those policies is the Developer Distribution Agreement, which can be found here: http://play.google.com/about/developer-distribution-agreement.html. By accepting the agreement, you are agreeing not to perform certain prohibited actions that are outlined within the agreement.

Another term of service that you agree to is the Developer Program Policies as defined here: http://play.google.com/about/developer-content-policy.html. This includes rules that prohibit spam, restrict content, and govern ad implementations, and it even outlines subscription and cancellation policies. Staying up-to-date on the current policies of Google Play is very important to avoid any negative repercussions for failure to comply with them.

## Billing the User

Unlike some other mobile platforms you might have used, the Android SDK does not currently provide built-in billing APIs that work directly from within applications. Instead, billing APIs are normally add-on APIs that are provided by the distribution channels.

For selling your applications on Google Play, you must register for a Google payments merchant account. Once registered with the Google Play Developer Console, you need to set up a merchant account.

Google Play allows you to sell your application in more than 130 different countries, enabling you to accept the currencies that your users are used to spending. Users will be able to make purchases from their Android devices or from the Web, and Google Play provides an easy way to track and manage the entire process. Google Play accepts many different forms of payment, including direct carrier billing, credit card, gift card, or a stored Google Play balance. Any revenue that you generate is paid out to you in monthly installments to your Google Wallet Merchant account.

If an application needs to charge ad hoc fees for goods sold within the application (that is, subscriptions or in-app products), the application developer must implement an in-app billing mechanism. Google Play provides an In-app Billing API for billing support within any application published to Google Play (http://d.android.com/google/play/billing/index.html). Android Pay is another method that allows you to sell physical goods and services within your application.

Building your own in-app billing system? Most Android devices can leverage the Internet, so using online billing services and APIs—PayPal, Amazon, or others, for example—is a common choice. Check with your preferred billing service to make sure it specifically allows mobile use and that the billing methods your application requires are available, feasible, and legal for your target users. Similarly, make sure any distribution channels you plan to use allow these billing mechanisms (as opposed to their own).
