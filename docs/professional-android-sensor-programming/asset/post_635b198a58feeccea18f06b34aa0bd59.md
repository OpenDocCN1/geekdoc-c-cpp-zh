
Errors: Various errors can occur. Figure 16-9 shows the dialogs Android shows when they do. The various errors are “No matches found,” “No speech heard,” and “Connection problem.” These conditions all return a resultCode of 0, whereas successful executions return a resultCode of RESULT_OK. Android does not return the error codes referenced in the RecognizerIntent documentation.

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_420_0.png)

FIGURE 16-9: Figure showing flow of speech dialogs ending in four possible outcomes

## Configuring and Processing the Result

Beyond configuring how the recognizer records speech, your app can also specify how the recognizer should interpret the recorded speech and what it should return. The possible extras are:

- LANGUAGE_MODEL: A required extra having a value of LANGUAGE_MODEL_FREE_FORM or LANGUAGE_MODEL_WEB_SEARCH. Each value causes the recognizer to use a certain “language model.”

The results from using either language model are very similar and the recognizer can recognize any speech using either option. However, the results will differ slightly in what possible speech-to-text conversions they return and in what order.

- Each language model is best suited to recognize the words for a certain manner of speaking. You should select the model that you think most closely corresponds to way your users speak in your app. Android’s speech input document advises that free form is for dictation and web search is for shorter, search-like phrases. (http://developer.android.com/resources/articles/speech-input.html)

- LANGUAGE: A voice string or a Locale.toString().

- MAX_RESULTS: The maximum number of possible speech-to-text conversions to return.

When the user completes a recognition, the recognizer returns some results within an Intent that contains two possible extras:

- RESULTS: An ArrayList<String> that contains strings representing possible speech-to-text conversions. It lists the strings in descending order of recognition confidence. For example, if you say “next step” the results could contain the following: “next step, next steps, next stat, next that, next best, nah that, yes that, neck that, next that.” The correct conversion happens to be first and other possibilities follow. Also, if your app sets RESULTS_PENDINGINTENT, and the RESULTS extra is empty, it means that there was a recognition failure.

- CONFIDENCE_SCORES: An optional float [] from 0.0 to 1.0 or -1.0 representing recognition confidence. Each value corresponds to a speech-to-text conversion in the RESULTS array in the same array position. A value of 0 means low confidence and 1.0 means high confidence. If the value is -1, it means the confidence value was unavailable. The confidence values are useful in helping the app make decisions about how to respond to a user’s utterance when an app does not understand it. For example, if the confidence scores are low and the possible conversions do not match any expected values, it might indicate that the app didn’t understand. If the confidence scores are high and the possible conversions do not match, it might indicate that the user said the wrong thing. Both suggest different app responses. Chapter 19 goes into greater detail about how to use the confidence score.

## RecognizerIntent Use Cases

You can use the RecognizerIntent in three ways, depending on what your app plans to do with the results. To activate the different use cases, your app uses a combination of an action type and potentially additional extras beyond the common ones already described.

Use case 1 is to return results to the calling Activity’s onActivityResult() method.

This is a basic use case in which an Activity sends a RecognizerIntent and receives the result. Listing 16-17 shows code that constructs an Intent with two extras, LANGUAGE_MODEL and PROMPT.

### LISTING 16-17: Creates a typical RecognizerIntent

```
public static Intent getSimpleRecognizerIntent(String prompt)
{
    Intent intent = new Intent(RecognizerIntent.ACTION_RECOGNIZE_SPEECH);
    intent.putExtra(RecognizerIntent.EXTRA_LANGUAGE_MODEL,
            RecognizerIntent.LANGUAGE_MODEL_WEB_SEARCH);
    intent.putExtra(RecognizerIntent.EXTRA_PROMPT, prompt);
    return intent;
}
```

Use case 2 is to handle results with a PendingIntent.

Normally, the recognizer returns results to the caller of startActivityForResult(). However, apps can make the recognizer send results along with a PendingIntent instead. To do so, an app sets the following extras:

- RESULTS_PENDINGINTENT: A PendingIntent for the recognizer to send with the recognition results.
- RESULTS_PENDINGINTENT_BUNDLE: A Bundle containing additional extras to pass with the PendingIntent. If an app sets this extra, the Intent’s receiver receives the recognition result extras as well as the contents of the bundle.

Using the PendingIntent could be useful to, for example, handle displaying search query results. In this scenario, your app would start a RecognizerIntent with a PendingIntent that would launch another Activity. The other Activity would interpret the recognition results and display a list of matching database entries.

Listings 16-18 and 16-19 show how to use a PendingIntent to receive recognition results and display them. The code in Listing 16-18 configures a RecognizerIntent called intentToSend to send a PendingIntent along with data inside an extra named WHAT_YOU_ARE_TRYING_TO_SAY_INTENT_INPUT.

### LISTING 16-18: Configures a PendingIntent to receive the recognition results along with another extra

```
Intent pendingIntentSource =
    new Intent(this, SpeechRecognitionResultsActivity.class);
PendingIntent pi =
    PendingIntent.getActivity(this, 0, pendingIntentSource, 0);
Bundle extraInfoBundle = new Bundle();
// pass in what you are trying to say so the results activity can
// show it
extraInfoBundle
    .putString(
    SpeechRecognitionResultsActivity.
    WHAT_YOU_ARE_TRYING_TO_SAY_INTENT_INPUT,
    whatYouAreTryingToSay.getText().toString());
```

### LISTING 16-18 (continued)

```
// set the variables in the intent this is sending
intentToSend.putExtra(RecognizerIntent.EXTRA_RESULTS_PENDINGINTENT, pi);
intentToSend.putExtra(
    RecognizerIntent.EXTRA_RESULTS_PENDINGINTENT_BUNDLE,
    extraInfoBundle);
```

The code in Listing 16-19 is an Activity that receives the Intent, and displays the recognition results and the WHAT_YOU_ARE_TRYING_TO_SAY_INTENT_INPUT value. The Activity reports an error dialog if the passed-in Intent does not contain EXTRA_RESULTS.

Figure 16-10 shows a possible result of running the code.

### LISTING 16-19: Activity to receive the PendingIntent and display its contents

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_423_0.png)

```
public class SpeechRecognitionResultsActivity extends Activity
{
    private static final String TAG = "SpeechRecognitionResultsActivity";

    /**
     * for passing in the input
     */
    public static String WHAT_YOU_ARE_TRYING_TO_SAY_INTENT_INPUT =
            "WHAT_YOU_ARE_TRYING_TO_SAY_INPUT";

    private ListView log;

    private TextView resultsSummary;

    @Override
    protected void onCreate(Bundle savedInstanceState)
    {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.speechrecognition_result);
        Log.d(TAG, "SpeechRecognition Pending intent received");
        hookButtons();
        init();
    }

    private void hookButtons()
    {
        log = (ListView) findViewById(R.id.lv_resultlog);
        resultsSummary = (TextView) findViewById(R.id.tv_speechResultsSummary);
    }

    private void init()
    {
        if (getIntent() != null)
        {
            if (getIntent().hasExtra(WHAT_YOU_ARE_TRYING_TO_SAY_INTENT_INPUT))
            {
                String whatSayFromIntent =
                getIntent().getStringExtra(
                    WHAT_YOU_ARE_TRYING_TO_SAY_INTENT_INPUT);
                resultsSummary.setText(whatSayFromIntent);
            }

            if (getIntent().hasExtra(RecognizerIntent.EXTRA_RESULTS))
            {
                List<String> results =
                getIntent().getStringArrayListExtra(
                RecognizerIntent.EXTRA_RESULTS);
                ArrayAdapter<String> adapter =
                new ArrayAdapter<String>(this,
                R.layout.speechrecursivity_listitem,
                R.id.tv_speech_activity_result, results);
                log.setAdapter(adapter);
            }
            else
            {
                // if RESULT_EXTRA is not present, the recognition had an
                // error.
                DialogInterface.OnClickListener onClickFinish =
                new DialogInterface.OnClickListener()
                {
                @Override
                public void onClick(DialogInterface dialog,
                int which)
                {
                finish();
                }
                };

                AlertDialog a =
                new AlertDialog.Builder(this)
                .setTitle(
                getResources().getString(
                R.string.d_info)
                .setMessage(
                getResources()
                .getString(
                R.string.
                speechRecognitionFailed))
                .setPositiveButton(
                getResources().getString(R.string.d_ok),
                onClickFinish).create();
                a.show();
            }
        }
    }
}
```
