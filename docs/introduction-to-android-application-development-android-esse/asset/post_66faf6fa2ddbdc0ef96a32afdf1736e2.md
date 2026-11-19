
![](img/931f28a06e14c31e8292242490ebd567_541_0.png)

Figure 22.1 Generate Signed APK dialog of Android Studio.

![](img/931f28a06e14c31e8292242490ebd567_541_1.png)

Figure 22.2 New Key Store dialog of Android Studio.

## Warning

Make sure you choose a strong password for the key store. Remember where the key store is located, too. The same key is required to publish an upgrade to your application. If the key is checked into a revision-control system, the password helps protect it. However, you should consider adding an extra layer of privilege required to get to the key.

- 4. Click the OK button. The Generate Signed APK dialog should now look similar to Figure 22.3.

- 5. Click the Next button.

- 6. Select an appropriate APK Destination Folder for your application and click Finish (see Figure 22.4).

You now have created a fully signed and certified application package file. The application package is ready for publication. For more information about signing, and to learn how to automatically sign your application during the Android Studio build process, see the Android Developer website: http://d.android.com/tools/publishing/app-signing.html

## Note

If you are not using Android Studio, you can use the keytool and jarsigner command-line tools available within the JDK, in addition to the zipalign utility provided with the Android SDK, to create a suitable key and sign an application package file (.apk). Although zipalign is not directly related to signing, it optimizes the application package for more efficient use on Android.

![](img/931f28a06e14c31e8292242490ebd567_542_0.png)

Figure 22.3 Generate Signed APK information completely filled out.

![](img/931f28a06e14c31e8292242490ebd567_543_0.png)

Figure 22.4 Generate Signed APK with an APK Destination Folder selected.

## Testing the Release Version of Your Application Package

Now that you have configured your application for production, you should perform a final full testing cycle, paying special attention to subtle changes to the installation process. An important part of this process is to verify that you have disabled all debugging features so that logging has no negative impact on the functionality and performance of the application.

## Including All Required Resources

Before releasing your application, you need to make sure that all the required resources are available for access from your application. Testing that these resources are working properly and are accessible is extremely important. Also, be sure that the most recent versions of these resources are included.

## Readying Your Servers or Services

Make sure that your servers or any third-party services that your application accesses are stable and work well in a production setting. The last thing you want is to have a strong application with a weak back end. If your application is accessible via the Web, and not just a stand-alone application, ensuring proper and stable access to your servers and services should be a priority.

## Distributing Your Application

Now that you’ve prepared your application for publication, it’s time to get it out to users—for fun and profit. Before you publish, you may want to consider setting up an application website, tech support email address, help and feedback forum, Twitter/Facebook/Google+/social network du jour account, and any other infrastructure you may want or need to support your published application.

## Publishing to Google Play

Google Play is the most popular mechanism for distributing Android applications at the time of this writing. This is where a typical user purchases and downloads applications. As of this writing, it’s available to most, but not all, Android devices. As such, we show you how to check your package for preparedness, sign up for a Google Play Developer Console account, and submit your application for download to Google Play.

> Note
> Google Play is updated frequently. We have made every attempt to provide the latest steps for uploading and managing applications. However, these steps and the user interfaces described in this section may change at any time. Please login to and review the Google Play Developer Console website (https://play.google.com/apps/publish/) for the latest information.

## Signing Up for Publishing to Google Play

To publish applications through Google Play, you must register for a publisher account and set up a Google Payments merchant account.

> Note
> As of this writing, only developers (“merchants”) residing in certain approved countries may sell priced applications on Google Play due to international laws. Developers from many other countries can register for publisher accounts, but they may publish only free applications at this time. For a complete list of supported publisher countries, see https://support.google.com/googleplay/android-developer/table/3539140.

To sign up for a Google Play publisher account, you need to follow these steps:

- 1. Go to the Google Play Developer Console website at https://play.google.com/apps/publish.

- 2. Sign in with the Google account you want to use. If you do not yet have a Google account, click the Create account link and create one first.

- 3. You must first agree to the Google Play Developer distribution agreement by ticking the check box, as shown in Figure 22.5, and then pressing Continue to payment. As of this writing, a $25 (USD) one-time registration fee is required to publish applications.

- 4. Note that Google Wallet is used for registration payment processing, so you must also set up a Google Wallet account if you don’t already have one, as shown in Figure 22.6.

![](img/931f28a06e14c31e8292242490ebd567_545_0.png)

Figure 22.5 Accepting the Google Play Developer Distribution Agreement.

![](img/931f28a06e14c31e8292242490ebd567_545_1.png)

Figure 22.6 Setting up a Google Wallet account.

![](img/931f28a06e14c31e8292242490ebd567_546_0.png)

Figure 22.7 Accepting the $25 registration fee.

- 5. Once you have set up the Google Wallet account, you must then accept the $25 registration fee (shown in Figure 22.7).

- 6. You then proceed to Complete your Account details (see Figure 22.8). Enter the required information and click Complete registration.

> Tip
> Always print out the actual agreement you sign as part of the registration process, in case it changes in the future.

When you successfully complete these steps, you are presented with the home screen of the Google Play Developer Console, as seen in Figure 22.9. Signing up and paying to be an Android Developer does not create a Google Wallet Merchant account. A merchant account is used for payment processing purposes. From the Developer Console, you should be able to set up a merchant account by following the link in the lower-right section of the screen. If you are creating a paid app, feel free to set this up at any time.

## Uploading Your Application to Google Play

Now that you have an account registered for publishing applications to Google Play and have a signed application package, you are ready to upload it for publication.

![](img/931f28a06e14c31e8292242490ebd567_547_0.png)

Figure 22.8 Complete your Account details page.

![](img/931f28a06e14c31e8292242490ebd567_547_1.png)

Figure 22.9 The Developer Console start page.

From the main page of the Google Play Developer Console website, sign in and click the Publish an Android App on Google Play button. You should now see an Add New Application dialog, as seen in Figure 22.10.

From this page, you can create a new listing in the Developer Console for your application. In order to publish a new application, enter a Title and click the Upload APK button on this dialog. You will now see a new application listing requesting that you upload your first APK to Production (see Figure 22.11). There are three options for uploading presented: Production, Beta Testing, and Alpha Testing. The Beta and Alpha Testing options are for performing a Staged Rollout, which will be discussed later in this chapter.

When you click the Upload your first APK to Production button, you are presented with a dialog that allows you to upload an .apk file from your file system by dragging and dropping the file onto the upload space or by browsing and selecting the file.

![](img/931f28a06e14c31e8292242490ebd567_548_0.png)

Figure 22.10 The Add New Application dialog.

![](img/931f28a06e14c31e8292242490ebd567_548_1.png)

Figure 22.11 Google Play application upload form.
