
- Record.
- End recording.

A more detailed and thorough description of the MediaRecorder state machine is provided at the Android developer site at http://developer.android.com/reference/android/media/MediaRecorder.html

Once you’ve finished recording your media, call release on your MediaRecorder object to free the associated resources.

```
mediaRecorder.release();
```

## Configuring and Controlling Video Recording

As described in the state model above, before recording you must specify the input sources, output format, audio and video encoder, and an output file — in that order.

The setAudioSource and setVideoSource methods let you specify a MediaRecorder.AudioSource or MediaRecorder.VideoSource static constant that define the audio and video source, respectively.

Once you’ve selected your input sources, select the output format using the setOutputFormat method to specify a MediaRecorder.OutputFormat constant.

Use the set[audio/video]Encoder methods to specify an audio or video encoder constant from the MediaRecorder.[Audio/Video]Encoder class. Take this opportunity to set the frame rate or video output size if desired.

Finally, assign a file to store the recorded media using the setOutputFile method before calling prepare.

Listing 11-9 shows how to configure a MediaRecorder to record audio and video from the microphone and camera using the default format and encoder to a file on the SD card.

![](img/5eb9f29342b60beb1c2227e9ed685767_406_0.png)

### LISTING 11-9: Configuring the Media Recorder

```
MediaRecorder mediaRecorder = new MediaRecorder();
// Configure the input sources
mediaRecorder.setAudioSource(MediaRecorder.AudioSource.MIC);
mediaRecorder.setVideoSource(MediaRecorder.VideoSource.CAMERA);
// Set the output format
mediaRecorder.setOutputFormat(MediaRecorder.OutputFormat.DEFAULT);
// Specify the audio and video encoding
mediaRecorder.setAudioEncoder(MediaRecorder.AudioEncoder.DEFAULT);
mediaRecorder.setVideoEncoder(MediaRecorder.VideoEncoder.DEFAULT);
// Specify the output file
mediaRecorder.setOutputFile("/sdcard/myoutputfile.mp4");
// Prepare to record
mediaRecorder.prepare();
```

### Previewing Video Recording

When recording video, it's generally considered good practice to display a preview of the incoming video feed in real time. Using the setPreviewDisplay method, you can assign a Surface to display the video stream in real-time.

This works in much the same way as described earlier in this chapter when playing video using the MediaPlayer.

Start by creating a new Activity that includes a SurfaceView control as part of the UI, and which implements the SurfaceHolder.Callback interface.

Once the SurfaceHolder has been created, assign it to the MediaRecorder using the setPreviewDisplay method as shown in Listing 11-10.

The live video preview stream will begin displaying as soon as you make a call to prepare.

![](img/5eb9f29342b60beb1c2227e9ed685767_407_0.png)

### LISTING 11-10: Previewing video recording

```
public class MyActivity extends Activity implements SurfaceHolder.Callback
{
private MediaRecorder mediaRecorder;

@Override
public void onCreate(Bundle savedInstanceState) {
super.onCreate(savedInstanceState);
setContentView(R.layout.main);

SurfaceView surface = (SurfaceView) findViewById(R.id.surface);
SurfaceHolder holder = surface.getHolder();
holder.addCallback(this);
holder.setType(SurfaceHolder.SURFACE_TYPE_PUSH_BUFFERS);
holder.setFixedSize(400, 300);
}

public void surfaceCreated(SurfaceHolder holder) {
    if (mediaRecorder == null) {
        try {
            mediaRecorder.setAudioSource(MediaRecorder.AudioSource.MIC);
            mediaRecorder.setVideoSource(MediaRecorder.VideoSource.CAMERA);

            mediaRecorder.setOutputFormat(MediaRecorder.OutputFormat.DEFAULT);

            mediaRecorder.setAudioEncoder(MediaRecorder.AudioEncoder.DEFAULT);
            mediaRecorder.setVideoEncoder(MediaRecorder.VideoEncoder.DEFAULT);

            mediaRecorder.setOutputFile("/sdcard/myoutputfile.mp4");

            mediaRecorder.setPreviewDisplay(holder.getSurface());
            mediaRecorder.prepare();
        } catch (IllegalArgumentException e) {
            Log.d("MEDIA_PLAYER", e.getMessage());
        } catch (IllegalStateException e) {
            Log.d("MEDIA_PLAYER", e.getMessage());
        } catch (IOException e) {
            Log.d("MEDIA_PLAYER", e.getMessage());
        }
    }
}

public void surfaceDestroyed(SurfaceHolder holder) {
    mediaRecorder.release();
}

public void surfaceChanged(SurfaceHolder holder,
    int format, int width, int height) { }
```

## USING THE CAMERA AND TAKING PICTURES

The popularity of digital cameras (particularly within phone handsets) has caused their prices to drop just as their size has shrunk dramatically. It’s now becoming difficult to even find a mobile phone without a camera, and Android devices are certainly no exception.

The G1 was released in 2008 with a 3.2-megapixel camera. Today several devices feature 5-megapixel cameras, with one model sporting an 8.1-megapixel sensor.

The following sections will demonstrate the mechanisms you can use to control the camera and take photos within your applications.

### Using Intents to Take Pictures

The easiest way to take a picture using the device camera is using the ACTION_IMAGE_CAPTURE MediaStore static constant in an Intent passed to startActivityForResult.

```
startActivityForResult(new Intent(MediaStore.ACTION_IMAGE_CAPTURE),
    TAKE_PICTURE);
```

This will launch the camera Activity, allowing users to modify the image settings manually, and preventing you from having to rewrite the entire camera application.

The image capture action supports two modes, thumbnail and full image.

- Thumbnail By default, the picture taken by the image capture action will return a thumbnail Bitmap in the data extra within the Intent parameter returned in onActivityResult. As shown in Listing 11-11, call getParcelableExtra specifying the extra name data on the Intent parameter to return the bitmap as a Bitmap.

- Full image If you specify an output URI using a MediaStore.EXTRA_OUTPUT extra in the launch Intent, the full-size image taken by the camera will be saved to the specified location. In this case no thumbnail will be returned in the Activity result callback and the result Intent data will be null.

Listing 11-11 shows how to use the image capture action to capture either a thumbnail or full image using an Intent.

![](img/5eb9f29342b60beb1c2227e9ed685767_409_0.png)

### LISTING 11-11: Taking a picture using an Intent

```
private static int TAKE_PICTURE = 1;
private Uri outputFileUri;

private void getThumbnailPicture() {
    Intent intent = new Intent(MediaStore.ACTION_IMAGE_CAPTURE);
    startActivityForResult(intent, TAKE_PICTURE);
}

private void saveFullImage() {
    Intent intent = new Intent(MediaStore.ACTION_IMAGE_CAPTURE);
    File file = new File(Environment.getExternalStorageDirectory(),
        "test.jpg");
    outputFileUri = Uri.fromFile(file);
    intent.putExtra(MediaStore.EXTRA_OUTPUT, outputFileUri);
    startActivityForResult(intent, TAKE_PICTURE);
}

@Override
protected void onActivityResult(int requestCode,
    int resultCode, Intent data) {
    if (requestCode == TAKE_PICTURE) {
        Uri imageUri = null;
        // Check if the result includes a thumbnail Bitmap
        // (data == null) {
        if (data.hasExtra("data")) {
            Bitmap thumbnail = data.getParcelableExtra("data");
            // TODO Do something with the thumbnail
        }
    }
    else {
```
