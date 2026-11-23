
```java
.setTitle("Info")
.setMessage(
    "Please wait for the language data " +
    "to finish installing and try again.")
.setNegativeButton("Wait", onClickWait)
.setPositiveButton("Retry", onClickInstall).create();
a.show();
```

```java
private DialogInterface.OnClickListener makeOnClickInstallDialogListener()
{
    return new DialogInterface.OnClickListener()
    {
        @Override
        public void onClick(DialogInterface dialog, int which)
        {
            ttsInit.installLanguageData();
        }
    };
}
```

```java
private DialogInterface.OnClickListener makeOnFailedToInitHandler()
{
    return new DialogInterface.OnClickListener()
    {
        @Override
        public void onClick(DialogInterface dialog, int which)
        {
            finish();
        }
    };
}
```

```java
private void acquireGuess()
{
    Intent intent = new Intent(RecognizerIntent.ACTION_RECOGNIZE_SPEECH);
    intent.putExtra(RecognizerIntent.EXTRA_LANGUAGE_MODEL,
    RecognizerIntent.LANGUAGE_MODEL_WEB_SEARCH);
    intent.putExtra(RecognizerIntent.EXTRA_PROMPT,
    "What is the magic word?");
    recognize(intent);
}
```

## LISTING 16-22 (continued)

```java
public void speechNotAvailable()
{
    DialogInterface.OnClickListener onClickOk =
    makeOnFailedToInitHandler();
    AlertDialog a =
    new AlertDialog.Builder(this)
    .setTitle("Error")
    .setMessage(
    "This device does not support " +
    "speech recognition. Click ok to quit.")
    .setPositiveButton("Ok", onClickOk).create();
}

@Override
protected void directSpeechNotAvailable()
{
    // not using it
}

protected void languageCheckResult(String languageToUse)
{
    // not used
}

/**
 * determine if the user said the magic word and speak the result
 */
protected void receiveWhatWasHeard(List<String> heard,
        float[] confidenceScores)
{
    String magicWord = "tree";
    String mostLikelyThingHeard = heard.get(0);
    String message = "";
    if (mostLikelyThingHeard.equals(magicWord))
    {
        message =
                "Correct! You said the magic word: " + mostLikelyThingHeard;
    }
    else
    {
        message = "Wrong! The magic word is not: " + mostLikelyThingHeard;
    }

    AlertDialog a =
            new AlertDialog.Builder(this).setTitle("Result")
                    .setMessage(message).setPositiveButton("Ok", null)
                    .create();
    a.show();

    deactivateUi();
    HashMap<String, String> params = new HashMap<String, String>();
    params.put(TextToSpeech.Engine.KEY_PARAM_UTTERANCE_ID, "anyid");
    tts.speak(message, TextToSpeech.QUEUE_ADD, params);
}

protected void recognitionFailure(int errorCode)
{
    AlertDialog a =
            new AlertDialog.Builder(this)
                    .setTitle("Error")
                    .setMessage(
    SpeechRecognitionUtil
    .diagnoseErrorCode(errorCode)
    .setPositiveButton("OK", null).create();
a.show();
}

// activate and deactivate the UI based on various states
private void deactivateUi()
{
    Log.d(TAG, "deactivate ui");
    // don't enable until the initialization is complete
    speak.setEnabled(false);
}

private void activateUi()
{
    Log.d(TAG, "activate ui");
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

## Direct Speech Recognition Using SpeechRecognizer

The previous sections discussed how to send a RecognizerIntent to execute speech recognition. Sending a RecognizerIntent simplifies the code you need to write because it delegates the speech recognition process to a receiving Activity. However, this process can be insufficient for some apps.

Alternately, an app can use the SpeechRecognizer API to access lower-level information and get tighter control while the device is executing speech recognition. This book calls using the API “direct speech recognition.”

In particular, direct speech recognition is useful when:

- You want to show a different or no dialog while recording speech.
- You want your app to respond while recognition is taking place.
- You want your app to run speech recognition in the background while the user is doing something else.
- You want to better diagnose errors from the speech recognizer.
- You want access to some low-level details of the speech processing.

### TRY THIS

In the Try Speech screen you can try SpeechRecognizer by switching on the Use SpeechRecognizer parameter inside the Speech Parameters menu option. You can see how SpeechRecognizer gives the same output as sending a RecognizerIntent. One visible difference is that instead of showing a dialog, the app makes a toast to alert the user that speech recognition is occurring.

To use SpeechRecognizer an app needs to perform several steps. Listing 16-21, shown in the previous section, shows how SpeechRecognizingActivity does it. The necessary steps are as follows.

### For setup:

- Check if SpeechRecognizer is available by calling SpeechRecognizer.isRecognitionAvailable().
- Create a SpeechRecognizer by calling SpeechRecognizer.createSpeechRecognizer().
- Destroy SpeechRecognizer when done with it.
- Set a RecognitionListener.

### For execution:

- Set a recognizerIntent.EXTRA_CALLING_PACKAGE.
- Call startListening() with a configured RecognizerIntent.
- Optionally, alert the user that speech recognition is occurring.

The first part of setting up is to create a SpeechRecognizer object using SpeechRecognizer.createSpeechRecognizer(). SpeechRecognizingActivity creates a SpeechRecognizer once and maintains a single instance. It also cleans up the object during onPause().

The second part of setting up is to check whether the device supports using SpeechRecognizer. To do this an app needs to call SpeechRecognizer.isRecognitionAvailable(). The method checks for whether the app can respond to the RecognitionService.SERVICE_INTERFACE action. This action is different from the ACTION_RECOGNIZE_SPEECH action that apps need to check before sending the RecognizerIntent. Typically, if a device supports ACTION_RECOGNIZE_SPEECH, it will also

support RecognitionService.SERVICE_INTERFACE. Google Voice and other speech recognizers support both. However, it is possible that a user could activate a speech recognizer that does not support one or the other.

SpeechRecognizingActivity calls SpeechRecognizer.isRecognitionAvailable() when it checks ACTION_RECOGNIZE_SPEECH during onCreate(). It calls directSpeechNotAvailable() if it fails.

To execute SpeechRecognizer an app registers a RecognitionListener and calls startListening() with a configured recognizerIntent. An app can configure the RecognizerIntent by setting the various available extras such as EXTRA_SPEECH_INPUT_MINIMUM_LENGTH_MILLIS as previously described in this chapter.

As SpeechRecognizer collects speech, it calls the RecognitionListener with various callbacks. The callbacks give your app access to low-level details such as onBufferReceived(), which provides raw sound bytes. The callbacks also have state callbacks such as onBeginningOfSpeech() and onEndOfSpeech(), and report errors via onError(). None of these functions are available when sending the RecognizerIntent. The RecognitionListener receives results via onPartialResults() or onResults(). In contrast, when sending the recognizerIntent, an app receives results in the onActivityResult() method.

To implement this, SpeechRecognizingActivity contains a convenient recognizeDirectly() method and implements part of the RecognitionListener interface. When executing, recognizeDirectly() sets the calling package and starts speech recognition. Then, SpeechRecognizer calls back to SpeechRecognizingActivity when recognition is complete, partially complete, or when there is an error. SpeechRecognizingActivity responds by forwarding results to the abstract receiveWhatWasHeard() method in both cases.

## SUMMARY

This chapter showed you the mechanics of using the TTS and speech recognition APIs. It covered how to initialize and check for language support and provided you with reusable code to help you use the APIs in various ways. This chapter also contained a complete Activity that uses both technologies together.

Knowing how to use the APIs is not enough to implement voice actions, however. An app also has to process the list of recognitions and confidences to arrive at what the user most likely said so that your app can take the appropriate action. It also has to organize the voice action implementation to support multiple commands at a single prompt and to execute a sequence of voice actions if necessary. By using the approaches described in Chapters 17–19, and the mechanics learned in this chapter, you will be able fully implement sophisticated voice actions in your apps.
