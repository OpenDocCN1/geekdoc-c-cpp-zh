
EXIF data is used to store a wide range of metadata on photographs, including date and time, camera settings (such as make and model), and image settings (such as aperture and shutter speed), as well as image descriptions and locations.

To read an EXIF attribute, call getAttribute on the ExifInterface object, passing in the name of the attribute to read. The ExifInterface class includes a number of static TAG_* constants that can be used to access common EXIF metadata. To modify an EXIF attribute, use setAttribute, passing in the name of the attribute to read and the value to set it to.

Listing 11-19 shows how to read the location coordinates and camera model from a file stored on the SD card, before modifying the camera manufacturer details.

```
LISTING 11-19: Reading and modifying EXIF data

File file = new File(Environment.getExternalStorageDirectory(),
    "test.jpg");
try {
    ExifInterface exif = new ExifInterface(file.getCanonicalPath());
    // Read the camera model and location attributes
    String model = exif.getAttribute(ExifInterface.TAG_MODEL);
    float[] latLng = new float[2];
    exif.getLatLong(latLng);
    // Set the camera make
    exif.setAttribute(ExifInterface.TAG_MAKE, "My Phone");
} catch (IOException e) {
    Log.d("EXIF", e.getMessage());
}
```

## ADDING NEW MEDIA TO THE MEDIA STORE

By default, media files created by your application will be unavailable to other applications. As a result, it’s good practice to insert it into the Media Store to make it available to other applications.

Android provides two alternatives for inserting media into the Media Store, either using the Media Scanner to interpret your file and insert it automatically, or manually inserting a new record in the appropriate Content Provider.

### Using the Media Scanner

If you have recorded new media of any kind, the MediaScannerConnection class provides a simple way for you to add it to the Media Store without needing to construct the full record for the Media Store Content Provider.

Before you can use the scanFile method to initiate a content scan on your file, you must call connect and wait for the connection to the Media Scanner to complete.

This call is asynchronous, so you will need to implement a MediaScannerConnectionClient to notify you when the connection has been made. You can use this same class to notify you when the scan is complete, at which point you can disconnect your Media Scanner Connection.

This sounds more complex than it is. Listing 11-20 shows the skeleton code for creating a new MediaScannerConnectionClient that defines a MediaScannerConnection which is used to add a new file to the Media Store.

```
LISTING 11-20: Adding files to the Media Store using the Media Scanner

MediaScannerConnectionClient mediaScannerClient = new
MediaScannerConnectionClient() {
    private MediaScannerConnection msc = null;
    {
        msc = new MediaScannerConnection(getApplicationContext(), this);
        msc.connect();
    }
    public void onMediaScannerConnected() {
        msc.scanFile("/sdcard/test1.jpg", null);
    }
    public void onScanCompleted(String path, Uri uri) {
        msc.disconnect();
    }
};
```

### Inserting Media into the Media Store

Rather than relying on the Media Scanner you can add new media to the Media Store by creating a new ContentValues object and inserting it into the appropriate Media Store Content Provider yourself.

The metadata you specify here can include the title, time stamp, and geocoding information for your new media file, as shown in the code snippet below:

```
ContentValues content = new ContentValues(3);
content.put(Audio.AudioColumns.TITLE, "TheSoundandtheFury");
content.put(Audio.AudioColumns.DATE_ADDED,
    System.currentTimeMillis() / 1000);
content.put(Audio.Media.MIME_TYPE, "audio/amr");
```

You must also specify the absolute path of the media file being added.

```
content.put(MediaStore.Audio.Media.DATA, "/sdcard/myoutputfile.mp4");
```

Get access to the application's ContentResolver, and use it to insert this new row into the Media Store as shown in the following code snippet.

```
ContentResolver resolver = getContentResolver();
Uri uri = resolver.insert(MediaStore.Video.Media.EXTERNAL_CONTENT_URI,
    content);
```

Once the media file has been inserted into the Media Store you should announce its availability using a broadcast Intent as shown below.

```
sendBroadcast(new Intent(Intent.ACTION_MEDIA_SCANNER_SCAN_FILE, uri));
```

## RAW AUDIO MANIPULATION

The AudioTrack and AudioRecord classes let you record audio directly from the audio input hardware of the device, and stream PCM audio buffers directly to the audio hardware for playback.

Using the AudioTrack streaming mode you can process incoming audio and playback in near real time, letting you manipulate incoming or outgoing audio and perform signal processing on raw audio on the device.

While a detailed account of raw audio processing and manipulation is beyond the scope of this book, the following sections offer an introduction to recording and playing back raw PCM data.

### Recording Sound with AudioRecord

Use the AudioRecord class to record audio directly from the hardware buffers. Create a new AudioRecord object, specifying the source, frequency, channel configuration, audio encoding, and buffer size.

```
```java
int bufferSize = AudioRecord.getMinBufferSize(frequency,
    channelConfiguration,
    audioEncoding);

AudioRecord audioRecord = new AudioRecord(MediaRecorder.AudioSource.MIC,
    frequency, channelConfiguration,
    audioEncoding, bufferSize);
```
```

For privacy reasons, Android requires that the RECORD_AUDIO manifest permission be included in your manifest.

```
```xml
<uses-permission android:name="android.permission.RECORD_AUDIO"/>
```
```

The frequency, audio encoding, and channel configuration values will affect the size and quality of the recorded audio. Note that none of this meta-data is associated with the recorded files.

When your AudioRecord object is initialized, run the startRecording method to begin asynchronous recording, and use the read method to add raw audio data into the recording buffer:

```
```java
audioRecord.startRecording();
while (isRecording) {
    [ ... populate the buffer ... ]
    int bufferReadResult = audioRecord.read(buffer, 0, bufferSize);
}
```
```

Listing 11-21 records raw audio from the microphone to a file stored on the SD card. The next section will show you how to use an AudioTrack to play this audio.

![](img/5eb9f29342b60beb1c2227e9ed685767_417_0.png)

### LISTING 11-21: Recording raw audio with AudioRecord

```
```java
int frequency = 11025;
int channelConfiguration = AudioFormat.CHANNEL_CONFIGURATION_MONO;
int audioEncoding = AudioFormat.ENCODING_PCM_16BIT;
File file = new File(Environment.getExternalStorageDirectory(), "raw.pcm");

// Create the new file.
try {
    file.createNewFile();
} catch (IOException e) {
}

try {
    OutputStream os = new FileOutputStream(file);
    BufferedOutputStream bos = new BufferedOutputStream(os);
    DataOutputStream dos = new DataOutputStream(bos);

    int bufferSize = AudioRecord.getMinBufferSize(frequency,
            channelConfiguration,
            audioEncoding);

    short[] buffer = new short[bufferSize];

    // Create a new AudioRecord object to record the audio.
    AudioRecord audioRecord = new AudioRecord(MediaRecorder.AudioSource.MIC,
            frequency,
            channelConfiguration,
            audioEncoding, bufferSize);

    audioRecord.startRecording();

    while (isRecording()) {
        int bufferReadResult = audioRecord.read(buffer, 0, bufferSize);
        for (int i = 0; i < bufferReadResult; i++) {
            dos.writeShort(buffer[i]);
        }
    }

    audioRecord.stop();
    dos.close();
} catch (Throwable t) { }
```
```

### Playing Sound with AudioTrack

Use the AudioTrack class to play raw audio directly into the hardware buffers. Create a new AudioTrack object, specifying the streaming mode, frequency, channel configuration, and the audio encoding type and length of the audio to play back.

```
AudioTrack audioTrack = new AudioTrack(AudioManager.STREAM_MUSIC,
        frequency,
        channelConfiguration,
        audioEncoding,
        audioLength,
        AudioTrack.MODE_STREAM);
```

Because this is raw audio, there is no meta-data associated with the recorded files, so it’s important to correctly set the audio data properties to the same values as those used when recording the file.

When your AudioTrack is initialized, run the play method to begin asynchronous playback, and use the write method to add raw audio data into the playback buffer.

```
audioTrack.play();
audioTrack.write(audio, 0, audioLength);
```
