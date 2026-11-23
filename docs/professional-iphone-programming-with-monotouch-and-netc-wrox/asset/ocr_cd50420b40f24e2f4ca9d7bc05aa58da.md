```
base.ViewDidLoad ();

var videoUrl = NSUrl.FromString("http://example.com/video.mp4");
moviePlayer = new MPMoviePlayerController(videoUrl);

activityIndicator.StartAnimating();

var centre = NSNotificationCenter.DefaultCenter;
var preloadFinished = "MPMoviePlayerContentPreloadDidFinishNotification";
didFinishPreload = centre.AddObserver (preloadFinish,
	(notify) => {
		Console.WriteLine ("Start playing movie");
		activityIndicator.StopAnimating();
		moviePlayer.Play();
	});

var playbackFinished = "MPMoviePlayerPlaybackDidFinishNotification";
didFinishPlayback = centre.AddObserver (playbackFinished,
	(notify) => {
		Console.WriteLine ("Movie finished, Clean up");

		centre.RemoveObserver(didFinishPreload);
		centre.RemoveObserver(didFinishPlayback);

		activityIndicator.Hidden = true;

		moviePlayer.Dispose();
		moviePlayer = null;
	});
})
```

# # Customizing the Video Player

The functionality that the movie player provides is rather limited, allowing only two properties to be tweaked to your needs. These properties are ScalingMode and MovieControlMode.

Scaling mode sets the aspect ratio of the video playing. The options available for this are Fill, AspectFill, AspectFit, and None.

+   > Fill, as the name suggests, fills the screen with your video so both edges of the video fit on the screen, but the aspect ratio may not remain the same.
+   > AspectFill doesn't skew your video while filling the screen, but it does crop your video so that the video fits full on the screen leaving no gaps.
+   > AspectFit keeps the same aspect ratio for the video and fits it on the screen as best as possible for one edge of the video, but it might expose the background view if the video does not fit completely.
+   > None does not try to fit the video at all and plays it at its native size.