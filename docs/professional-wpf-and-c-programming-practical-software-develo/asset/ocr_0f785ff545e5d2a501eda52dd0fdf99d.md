```
```
// assign video file to Source property
xMediaPlayer.Source = new Uri (path,
UriKind.RelativeOrAbsolute);
// call Play method to play the video file
xMediaPlayer.Play ();
this.Title = "Video Player - " + videoName;
}
```
```