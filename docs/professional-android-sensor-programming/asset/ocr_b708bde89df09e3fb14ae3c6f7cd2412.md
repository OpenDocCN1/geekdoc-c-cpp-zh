```
{
    Intent recognizerIntent =
            new Intent(RecognizerIntent.ACTION_RECOGNIZE_SPEECH);
    recognizerIntent.putExtra(RecognizerIntent.EXTRA_LANGUAGE_MODEL,
            RecognizerIntent.LANGUAGE_MODEL_WEB_SEARCH);
    // accept partial results if they come
    recognizerIntent.putExtra(RecognizerIntent.EXTRA_PARTIAL_RESULTS, true);
    SpeechRecognizerUtil.recognizeSpeechDirectly(context,
            recognizerIntent, this, getSpeechRecognizer());
}
```

```
public void stop() {
    if (getSpeechRecognizer() != null)
    {
        getSpeechRecognizer().stopListening();
        getSpeechRecognizer().cancel();
        getSpeechRecognizer().destroy();
    }
}
```

```
@Override
public void onResults(Bundle results)
{
    Log.d(TAG, "full results*");
    receiveResults(results);
}
```

```
@Override
public void onPartialResults(Bundle partialResults)
{
    Log.d(TAG, "partial results*");
    receiveResults(partialResults);
}
```

```
/**
 * common method to process any results bundle from {@link SpeechRecognizer}
 */
private void receiveResults(Bundle results)
{
    if ((results != null)
            && results.containsKey(SpeechRecognizer.RESULTS_RECOGNITION))
    {
        List<String> heard =
                results.getStringArrayList(SpeechRecognizer.RESULTS_RECOGNITION);
        float[] scores =
                results.getFloatArray(SpeechRecognizer.CONFIDENCE_SCORES);
        receiveWhatWasHeard(heard, scores);
    }
    else
    {
        Log.d(TAG, "no results*");
    }
}
```