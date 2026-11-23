```
```java
private void setTtsListener() {
    final SayMagicWordDemo callWithResult = this;
    if (Build.VERSION.SDK_INT >= 15)
    {
        int listenerResult =
            tts.setOnUtteranceProgressListener(
                new UtteranceProgressListener()
                {
                    @Override
                    public void onDone(String utteranceId)
                    {
                        callWithResult.onDone(utteranceId);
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
                        callWithResult.onDone(utteranceId);
                    }
                });
        if (listenerResult != TextToSpeech.SUCCESS)
        {
            Log.e(TAG, "failed to add utterance completed listener");
        }
    }
}
public void onDone(String utteranceId)
{
```
```