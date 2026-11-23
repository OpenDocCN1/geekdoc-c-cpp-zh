+   > Start the playback.
+   > Pause or stop the playback prior to its completing.
+   > Playback complete.

A more detailed and thorough description of the Media Player state machine is provided at the Android developer site at `http://developer.android.com/reference/android/media/MediaPlayer.html#StateDiagram`

To play a media resource you need to create a new `MediaPlayer` instance, initialize it with a media source, and prepare it for playback.

The following section describes how to initialize and prepare the Media Player. After that, you’ll learn to control the playback to start, pause, stop, or seek the prepared media.

In each case, once you’ve finished playback, call `release` on your Media Player object to free the associated resources:

```
mediaPlayer.release();
```

Android supports a limited number of simultaneous Media Player objects; not releasing them can cause runtime exceptions when the system runs out of resources.

# # Preparing Audio for Playback

There are a number of ways you can play audio content through the Media Player. You can include it as an application resource, play it from local files or Content Providers, or stream it from a remote URL.

# # Packaging Audio as an Application Resource

You can include audio files in your application package by adding them to the `res/raw` folder of your resources hierarchy.

Raw resources are not compressed or manipulated in any way when packaged into your application, making them an ideal way to store pre-compressed files such as audio content.

To access a raw resource simply use the lowercase filename without an extension, as shown in Listing 11-1.

# # Initializing Audio Content for Playback

To play back audio content using the Media Player, you need to create a new Media Player object and set the data source of the audio in question.

To play back audio using the Media Player, you can use the static `create` method, passing in the application Context and one of the following (as shown in Listing 11-1):

+   > A resource identifier
+   > A URI to a local file using the `file://` schema
+   > A URI to an online audio resource as a URL
+   > A URI to a local Content Provider row