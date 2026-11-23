
![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_392_0.png)

FIGURE 16-3 Screens a user could see while an app is initializing TextToSpeech

Android makes it easy for an app to move the user to Google Play via sending an Intent with a TextToSpeech.Engine.ACTION_INSTALL_TTS_DATA action. The action executes an android.intent.action.VIEW action for market://search?q=pname:com.svox.langpack.installer.

To use the Intent external code responds to the onRequireLanguageData() callback. In that callback, the external code can optionally prompt the user, and decide whether or not to proceed with installing the language data. If the app decides that it should install the language data it makes a call to the TextToSpeechInitializer.installLanguage() method. Listing 16-5 shows how the method sends an Intent with an ACTION_INSTALL_TTS_DATA action.

### Listing 16-5: Launch install language data

```java
public void installLanguageData() {
    // waiting for the download
    LanguageDataInstallBroadcastReceiver.setWaiting(context, true);

    Intent installIntent = new Intent();
    installIntent.setAction(TextToSpeech.Engine.ACTION_INSTALL_TTS_DATA);
    context.startActivity(installIntent);
}
```

Once an app sends the Intent, Android should take the user to Google Play where they can start downloading the language data. However, your app should handle the case where the user restarts your app before the device completes the data installation. This situation will cause your app's language data check to fail, and potentially trigger sending the user to Google Play again.

Sending the user to the Google Play again will not help the download happen faster nor help the user start using your app. The result could be a loop that confuses and frustrates the user.

To handle this conundrum, the language installer bootstraps an Intent with TextToSpeech.Engine.ACTION_TTS_DATA_INSTALLED when it completes installation. Your app can listen for this Intent and notify the user to retry after the language is installed.

The code for this chapter handles this by using shared preferences. It sets a “waiting” shared preference before sending the user to the Google Play. Then a BroadcastReceiver switches the preference when the installation completes. When a user starts the data check, the app checks the “waiting” shared preference and informs the user appropriately before resending the user to the Google Play.

Implementing this plan involves setting and checking the shared preference, a new LanguageDataInstallBroadcastReceiver class, and code within two parts of TextToSpeechInitializer. First, the installLanguageData() method from Listing 16-5 sets the “waiting” preference before initiating the install. Second, the LanguageDataInstallBroadcastReceiver class, shown in Listing 16-6, clears the “waiting” preference when it receives the appropriate broadcast. It requires the manifest entry, shown in Listing 16-7, to receive the correct broadcast. Third, the isLanguageAvailable() method from Listing 16-3 checks the preference using LanguageDataInstallBroadcastReceiver.isWaiting() and reports the result to the TextToSpeechStartupListener.

### Listing 16-6: Broadcast listener to track when language data is installed

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_393_0.png)

```java
public class LanguageDataInstallBroadcastReceiver extends BroadcastReceiver
{
    private static final String TAG = "LanguageDataInstallBroadcastReceiver";

    private static final String PREFERENCES_NAME = "installedLanguageData";

    private static final String WAITING_PREFERENCE_NAME =
        "WAITING_PREFERENCE_NAME";

    private static final Boolean WAITING_DEFAULT = false;

    public LanguageDataInstallBroadcastReceiver()
    {
    }

    @Override
    public void onReceive(Context context, Intent intent)
    {
        if (intent.getAction().equals(
            TextToSpeech.Engine.ACTION_TTS_DATA_INSTALLED))
        {
            Log.d(TAG, "language data preference: " + intent.getAction());
            // clear waiting state
            setWaiting(context, false);
        }
    }

    /**
     * check if the receiver is waiting for a language data install
     */
    public static boolean isWaiting(Context context) {
        SharedPreferences preferences;
        preferences =
            context.getSharedPreferences(PREFERENCES_NAME,
                    Context.MODE_WORLD_READABLE);
        boolean waiting =
            preferences
                .getBoolean(WAITING_PREFERENCE_NAME, WAITING_DEFAULT);
        return waiting;
    }

    /**
     * start waiting by setting a flag
     */
    public static void setWaiting(Context context, boolean waitingStatus) {
        SharedPreferences preferences;
        preferences =
            context.getSharedPreferences(PREFERENCES_NAME,
                    Context.MODE_WORLD_WRITEABLE);
        Editor editor = preferences.edit();
        editor.putBoolean(WAITING_PREFERENCE_NAME, waitingStatus);
        editor.commit();
    }
}
```

code snippet LanguageDataInstallBroadcastReceiver.java

### Listing 16-7: AndroidManifest.xml entry to activate the BroadcastReceiver

```xml
<receiver
    android:name="root.gast.speech.tts.LanguageDataInstallBroadcastReceiver">
    <intent-filter>
        <action
            android:name="android.speech.tts.engine.TTS_DATA_INSTALLED" />
    </intent-filter>
</receiver>
```

## Setting TTS Listener

A final part of the setup is to optionally set an OnProgressUpdatedListener. TextToSpeech calls the OnProgressUpdatedListener when it starts speaking, or when there is an error. The methods contain an utteranceId parameter which is useful in various ways to help apps know when speaking a certain utterance has completed. Subsequent sections in this chapter and other chapters utilize it in various ways.

At the moment, setting the listener is somewhat awkward. First, it is an abstract class that an app must extend. This means your Activity cannot extend it. One way around this is to use an anonymous class. Second, setting the listener can also produce some error codes that an app may check. Third, an app needs to set the listener only after it is initialized. Fourth, UtteranceProgressListener is a new class in Android 4.0.3. To be backward compatible, an app needs to insert a build version check. All this means it takes several lines of code to set the listener in a way that is convenient to use and backward compatible.

Listing 16-22 shows code that sets the listener after successful initialization in its setTtsListener() method. If the app's API level is greater than or equal to 15, version 4.0.3 or greater, the app uses UtteranceProgressListener. Otherwise, it uses an older OnUtteranceCompletedListener interface. In either case, the resulting listener calls an onDone() method.

## Summary of Initialization Procedure

In summary, the classes described thus far implement a procedure that initializes the TextToSpeech object using a Locale and callback to an interface implementation that decides how to process the possible outcomes. Using the procedure, an app can reliably obtain an initialized TextToSpeech object that is ready for use. The Testing TTS initialization note shows instructions for how to test the initialization process on an emulator.

The next section discusses an alternate initialization procedure that uses the same code as this one with a different method for checking language availability. The check uses the TextToSpeech.Engine.ACTION_CHECK_TTS_DATA action. The next section also describes other uses of the action besides initialization.

## Testing the TTS Initialization

The initialization process is difficult to debug or test. It's likely that your device has the language data already installed. If so, your device will never need the initialization procedure. Even if your device does not have the language data, once you install it, there is no way to uninstall it via the Android user interface. Fortunately, you can still test using an emulator.

The language data files reside inside a protected area of the Android operating system. Therefore, you need to use an emulator to access it. Follow the procedure outlined here to use adb to accomplish it.

## Manual language data uninstallation procedure:

- 1. Start an emulator with version greater than 2
- 2. Execute: adb remount
- 3. Execute: adb shell rm -r /system/tts/lang_pico/*

Next, the emulator requires some additional steps because it cannot run Google Play. Without Google Play the emulator must get the language data from somewhere else. You can simulate the install by performing a manual install of the data using the following procedure.
