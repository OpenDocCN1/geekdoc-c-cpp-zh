# LISTING 14-5 (continued)

```
{
    Log.e(TAG, "failed to record, recorder already being used", se);
    heard = false;
}
return heard;
}

@Override
protected void onPostExecute(Boolean result)
{
    // update UI
    if (result)
    {
        AudioTaskUtil.appendToStartOfLog(log, "heard clap at "
        + AudioTaskUtil.getNow());
    }
    else
    {
        AudioTaskUtil.appendToStartOfLog(log, "heard no claps");
        setDoneMessage();
        super.onPostExecute(result);
    }
}

@Override
protected void onCancelled()
{
    AudioTaskUtil.appendToStartOfLog(log, "cancelled " + taskName);
    setDoneMessage();
    super.onCancelled();
}

private void setDoneMessage()
{
    status.setText(context.getResources().getString(
    R.string.audio_status_stopped));
}
```

Now that you know how to record maximum amplitude, the next section shows you how to analyze the maximum amplitude to implement a clapper.

# IMPLEMENTING A CLAPPER

The previous sections described how to record maximum amplitude. To use the described code, an app needs to provide an AmplitudeClipListener. Listing 14-6 shows the implementation of one that listens for a single clap. The heard() method checks maxAmplitude value against a threshold to determine if it heard a clap.