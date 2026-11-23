# LISTING 19-12 (continued)

```
{
    if (intent
        .getBooleanExtra(
        SpeechActivationService.ACTIVATION_RESULT_INTENT_KEY,
        false))
    {
        Log.d(TAG,
        "ShowResultsSpeechActivationBroadcastReceiver taking action");
        // launch something that prompts the user...
        Intent i = new Intent(context, SpeechRecognitionLauncher.class);
        i.setFlags(Intent.FLAG_ACTIVITY_NEW_TASK);
        context.startActivity(i);
    }
}
}
```

# TRY THIS

You can turn the service on and off for different activation methods using the '...' Activation Service Control button.

# SUMMARY

Speech activation begins the speech recognition process. To implement it, an app needs to allow the user to start a SpeechActivator, detect when a speech activation occurs, and start the speech recognizer when it does.

An app can allow the user to activate speech only within an Activity or allow the user to activate it at any time using a service. This chapter described how to implement both scenarios.

An app can detect speech activation in many ways. To implement certain voice actions, especially ones that operate hands-free or eyes-free, an app has to allow the user to activate speech using other means than a button. This chapter described four alternative techniques that use the device’s sensors instead.

Besides implementation details, starting speech recognition also involves intelligently handling the time delays that occur between when the app detects speech activation and when the app starts recording speech. The delays can make speech activation awkward to use. Prompts and user training are possible ways to help the user be successful despite the delays.

The discussion of speech activation in this chapter concludes the part of this book that describes how to use speech recognition and Text-To-Speech to implement Voice User Interfaces (VUI). The chapters in this part showed that implementing VUIs involves much more than starting a RecognizerIntent. It requires proper design to create usable VUIs, matching techniques to reliably interpret the recognizer’s responses, and supporting code to organize voice action execution and handle speech activation. This part described the strategies and code libraries you need to wisely and quickly implement VUIs in your app. Use them to let your users enjoy the benefits of speaking to their Android.