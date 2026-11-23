![](bbox=[0.07, 0.1, 0.86, 0.42])

FIGURE 16-3 Screens a user could see while an app is initializing TextToSpeech

Android makes it easy for an app to move the user to Google Play via sending an Intent with a TextToSpeech.Engine.ACTION_INSTALL_TTS_DATA action. The action executes an android.intent.action.VIEW action for market://search?q=pname:com.svox.langpack.installer.

To use the Intent external code responds to the onRequireLanguageData() callback. In that callback, the external code can optionally prompt the user, and decide whether or not to proceed with installing the language data. If the app decides that it should install the language data it makes a call to the TextToSpeechInitializer.installLanguage() method. Listing 16-5 shows how the method sends an Intent with an ACTION_INSTALL_TTS_DATA action.

# LISTING 16-5: Launch install language data

```
```java
public void installLanguageData() {
    // // waiting for the download
    LanguageDataInstallBroadcastReceiver.setWaiting(context, true);

    Intent installIntent = new Intent();
    installIntent.setAction(TextToSpeech.Engine.ACTION_INSTALL_TTS_DATA);
    context.startActivity(installIntent);
}
```
```

Once an app sends the Intent, Android should take the user to Google Play where they can start downloading the language data. However, your app should handle the case where the user restarts your app before the device completes the data installation. This situation will cause your app's language data check to fail, and potentially trigger sending the user to Google Play again.