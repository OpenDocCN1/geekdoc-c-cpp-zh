
## LISTING 16-10: Plays a demo script consisting of earcons, silence, and synthesized and prerecorded speech

```java
private static final String LAST_SPOKEN = "lastSpoken";

private void playScript()
{
    Log.d(TAG, "started script");
    //setup
    //// to send back when saying the last phrase
    ////so the app can re-enable the "speak" button
    HashMap<String, String> lastSpokenWord = new HashMap<String, String>();
    lastSpokenWord.put(TextToSpeech.Engine.KEY_PARAM_UTTERANCE_ID, LAST_SPOKEN);

    ////add earcon
    final String EARCON_NAME = "*[tone]*";
    tts.addEarcon(EARCON_NAME, "*root.gast.playground*", R.raw.tone);
    ////add prerecorded speech
    final String CLOSING = "*[Thank you]*";
    tts.addSpeech(CLOSING, "*root.gast.playground*", R.raw.enjoytesapplication);

    ////pass in null to most of these because we do not want a callback to
    ////onDone
    tts.playEarcon(EARCON_NAME, TextToSpeech.QUEUE_ADD, null);
    tts.playSilence(1000, TextToSpeech.QUEUE_ADD, null);
    tts.speak(
        " Attention readers: Use the try button to experiment with' " +
        " Text to Speech. Use the diagnostics button to see ' " +
        " detailed Text to Speech engine information.",
        TextToSpeech.QUEUE_ADD, null);
    tts.playSilence(100, TextToSpeech.QUEUE_ADD, null);
    tts.speak(CLOSING, TextToSpeech.QUEUE_ADD, lastSpokenWord);
}
```

code snippet TextToSpeechDemo.java

First, the playScript() method code defines lastSpokenWord to hold an utterance ID. The onDone() method, shown in Listing 16-11, uses the ID to know when to re-enable the Speak button. For the other utterances, playScript() passes null for a parameter. Not specifying an utterance ID causes TextToSpeech to not call onDone() at the end of those utterances.

## LISTING 16-11: onDone reenables the view

```java
private void onDone(final String utteranceId)
{
    Log.d(TAG, "utterance completed: " + utteranceId);
    runOnUiThread(new Runnable()
    {
        @Override
        public void run()
        {
            if (utteranceId.equals(LAST_SPOKEN))
            {
                setViewToDoneSpeaking();
            }
        }
    });
}
```

Next, playScript() adds a mapping for one earcon and one prerecorded speech instance. The earcon is named “tone1” and comes from a resource .wav file within the raw directory called tone. The speech is named “Thank you!” and references a resource called enjoytextappstation.

After adding the earcon and prerecorded speech, the code adds audio to the TextToSpeech queue. First it plays the earcon with a call to playEarcon() by passing the “tone1” name. Then, it plays silence for 1000 milliseconds. Next, it calls speak() with some text. This causes TextToSpeech to convert the text to audio and play it. Following that, the app plays silence again and ends with playing prerecorded speech by passing in “Thank you!” to speak().

### TRY THIS

Click the Text-to-Speech “demo” button and click Speak to hear the script.

Thus far, you’ve examined two parts of the TextToSpeech API: initializing and speaking. You need a few other pieces of code to create an app that can use TTS. Listing 16-12 shows the complete code for TextToSpeechDemo that contains the additional code that you need. The code does the following:

- Calls shutdown in the onDestroy() method
- Uses various dialogs to inform the user what is happening during initialization
- Turns on and off the Speak button based on whether or not the app is speaking
- Deactivates the Speak button while TextToSpeech is initializing

## LISTING 16-12: Demonstrates initializing and using TTS to play a script

```java
public class TextToSpeechDemo extends Activity implements
TextToSpeech.OnInitListener
{
    private static final String TAG = "TextToSpeechDemo";
    private Button speak;
    private Button stopSpeak;
    private static final String LAST_SPOKEN = "lastSpoken";
```

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_406_0.png)

```java
private TextToSpeechInitializer ttsInit;
private TextToSpeech tts;

@Override
public void onCreate(Bundle savedInstanceState)
{
    super.onCreate(savedInstanceState);
    setContentView(R.layout.ttsdemo);
    hookButtons();
    init();
}

private void hookButtons()
{
    speak = (Button) findViewById(R.id.btn_speak);
    speak.setOnClickListener(new View.OnClickListener()
    {
        @Override
        public void onClick(View v)
        {
            setViewToWhileSpeaking();
            playScript();
        }
    });

    stopSpeak = (Button) findViewById(R.id.btn_stop_speak);
    stopSpeak.setOnClickListener(new View.OnClickListener()
    {
        @Override
        public void onClick(View v)
        {
            setViewToDoneSpeaking();
            tts.stop();
        }
    });
}

private void init()
{
    deactivateUI();
    ttsInit = new TextToSpeechInitializer(this, Locale.getDefault(), this);
}

@Override
public void onSuccessfulInit(TextToSpeech tts)
{
    Log.d(TAG, "successful init");
    this.tts = tts;
    activateUI();
    speechListener();
)
/**
 * set the TTS listener to call (@link #onDone(String)) depending on the
 * Build.VERSION.SDK_INT
 */
private void setTtsListener()
{
    if (Build.VERSION.SDK_INT >= 15)
    {
        int listenerResult =
            tts.setOnUtteranceProgressListener(new UtteranceProgressListener()
            {
                @Override
                public void onDone(String utteranceId)
                {
                    TextToSpeechDemo.this.onDone(utteranceId);
                }

                @Override
                public void onError(String utteranceId)
                {
                    Log.e(TAG, "TTS error");
                }

                @Override
                public void onStart(String utteranceId)
                {
                    Log.d(TAG, "TTS start");
                }
            });
        if (listenerResult != TextToSpeech.SUCCESS)
        {
            Log.e(TAG, "failed to add utterance progress listener");
        }
    }
    else
    {
        int listenerResult =
            tts.setOnUtteranceCompletedListener(
            new OnUtteranceCompletedListener()
            {
                @Override
                public void onUtteranceCompleted(String utteranceId)
                {
                    TextToSpeechDemo.this.onDone(utteranceId);
                }
            });
        if (listenerResult != TextToSpeech.SUCCESS)
        {
            Log.e(TAG, "failed to add utterance completed listener");
        }
    }
}

private void onDone(final String utteranceId)
{
    Log.d(TAG, "utterance completed: " + utteranceId);
    runOnUiThread(new Runnable()
    {
        @Override
        public void run()
        {
            if (utteranceId.equals(LAST_SPOKEN))
            {
                setViewToDoneSpeaking();
            }
        }
    });
}

@Override
public void onFailedToInit()
{
    DialogInterface.OnClickListener onClickOk = makeOnFailedToInitHandler();
    AlertDialog a =
        new AlertDialog.Builder(this).setTitle("Error")
        .setMessage("Unable to create text to speech")
        .setNeutralButton("OK", onClickOk).create();
    a.show();
}

@Override
public void onRequireLanguageData()
{
    DialogInterface.OnClickListener onClickOk =
        makeOnClickInstallDialogListener();
    DialogInterface.OnClickListener onClickCancel =
        makeOnFailedToInitHandler();
    AlertDialog a =
        new AlertDialog.Builder(this)
        .setTitle("Error")
        .setMessage(
            "Requires Language data to proceed, " +
            "would you like to install?")
        .setPositiveButton("OK", onClickOk)
        .setNegativeButton("Cancel", onClickCancel).create();
    a.show();
}

@Override
public void onWaitingForLanguageData()
{
    // either wait for install
    DialogInterface.OnClickListener onClickWait =
        makeOnFailedToInitHandler();
    DialogInterface.OnClickListener onClickInstall =
        makeOnClickInstallDialogListener();
}
```
