```
LISTING 19-7 (continued)

private SpeechActivationListener listener;

private Context context;

private MaxAmplitudeRecorder recorder;

private static final String TEMP_AUDIO_DIRECTORY = "tempaudio";

/**
 * time between amplitude checks
 */
private static final int CLIP_TIME = 1000;

public ClapperSpeechActivationTask(Context context,
SpeechActivationListener listener)
{
this.context = context;
this.listener = listener;
}

@Override
protected void onPreExecute()
{
super.onPreExecute();
}

@Override
protected Boolean doInBackground(Void... params)
{
boolean heard = detectClap();
return heard;
}

/**
* start detecting a clap, return when done
*/
private boolean detectClap()
{
SingleClapDetector clapper =
new SingleClapDetector(SingleClapDetector.AMPLITUDE_DIFF_MED);
Log.d(TAG, "recording amplitude");
String audioStorageDirectory =
context.getExternalFilesDir(TEMP_AUDIO_DIRECTORY)
+ File.separator + "audio.3gp";
// pass in this so recording can stop if this task is canceled
MaxAmplitudeRecorder recorder =
new MaxAmplitudeRecorder(CLIP_TIME, audioStorageDirectory,
clapper, this);
```