```
SpeechRecognitionUtil
    .diagnoseErrorCode(errorCode)
    .setPositiveButton("OK", null).create();
a.show();
}

// activate and deactivate the UI based on various states
private void deactivateUi()
{
    Log.d(TAG, "deactivate ui*");
    // don't enable until the initialization is complete
    speak.setEnabled(false);
}

private void activateUi()
{
    Log.d(TAG, "activate ui*");
    speak.setEnabled(true);
}

@Override
protected void onDestroy()
{
    tts.shutdown();
    super.onDestroy();
}
}
```

Thus far, this chapter has covered how to send a RecognizerIntent by using the recognize() method. There is an alternative method to using speech recognition that uses the SpeechRecognizer class instead of RecognizerIntent. In addition to supporting RecognizerIntent, the code just described in this section also supports the alternative, SpeechRecognizer approach via a recognizeDirectly() method. The next section describes using it in detail and the code that SpeechRecognizingActivity uses to implement the recognizeDirectly() method.

# Direct Speech Recognition Using SpeechRecognizer

The previous sections discussed how to send a RecognizerIntent to execute speech recognition. Sending a RecognizerIntent simplifies the code you need to write because it delegates the speech recognition process to a receiving Activity. However, this process can be insufficient for some apps.

Alternately, an app can use the SpeechRecognizer API to access lower-level information and get tighter control while the device is executing speech recognition. This book calls using the API “direct speech recognition.”

In particular, direct speech recognition is useful when: