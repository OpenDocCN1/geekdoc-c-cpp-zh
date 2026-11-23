Listing 16-21 contains the abstract SpeechRecognizingActivity class. It has four methods that the extending class must implement to handle various callbacks from initialization and receiving recognition results. It has two methods the extending class may call.

For initialization, SpeechRecognizingActivity executes the speech availability check during onCreate(). If the device doesn’t support speech recognition, SpeechRecognizingActivity calls speechNotAvailable(). If the extending Activity requests a language check via the checkPor- language() method, SpeechRecognizingActivity calls languageCheckResult() with the result.

For executing, SpeechRecognizingActivity provides a recognize() method to send a passed-in RecognizeIntent. Using recognize() ensures that onActivityResult() can properly process the recognition result. When onActivityResult() receives recognition results, it either calls receive- WhatWasHeard() with the results, or recognitionFailure() if there was a recognition problem.

SpeechRecognizingActivity also provides different methods for direct speech recognition using SpeechRecognizer instead of RecognitionIntent. The next section describes how to use those.

# LISTING 16-21: Abstract Activity to handle common speech recognition processes

```
public abstract class SpeechRecognizingActivity extends Activity implements RecognitionListener
{
    private static final String TAG = "SpeechRecognizingActivity";

    /**
     * code to identify return recognition results
     */
    public static final int VOICE_RECOGNITION_REQUEST_CODE = 1234;

    public static final int UNKNOWN_ERROR = -1;

    private SpeechRecognizer recognizer;

    // private VoiceAction active;

    @Override
    protected void onCreate(Bundle savedInstanceState)
    {
        super.onCreate(savedInstanceState);

        boolean recognizerIntent =
                SpeechRecognizer.isSpeechAvailable(this);
        if (!recognizerIntent)
        {
            speechNotAvailable();
        }
        boolean direct = SpeechRecognizer.isRecognitionAvailable(this);
        if (!direct)
        {
            directSpeechNotAvailable();
        }
    }
}
```