Using the MPMovieScalingMode enumeration, you can set the ScalingMode to any of the options in this list. See Figures 10-10 through 10-13 for examples of each scaling mode. The background of the player is set to blue (which shows as a lighter gray in the printed version of the figure you are looking at) so you can see the difference between the video size and the player size. Notice in this example that Aspect Fit and Fill video are the same. This is because the ratio of the video allows the edges of the video to fit on the screen without needing to change the aspect ratio.

![](bbox=[0.095, 0.225, 0.52, 0.46])

![](bbox=[0.54, 0.225, 0.98, 0.46])

![](bbox=[0.095, 0.47, 0.52, 0.7])

![](bbox=[0.54, 0.47, 0.98, 0.7])

The other property that you can modify for a video player is the MovieControlMode property. Using the MPMovieControlMode enumeration, you can set the control mode to Default, Hidden, or VolumeOnly. Figures 10-14 and 10-15 show the Default and VolumeOnly control modes. Hidden hides all the default actions on the screen; this is useful if you want to provide your own user interface over the top of a video.

The movie player presents itself on the screen as a key window. To add a custom interface over the top of the movie player's key window, you can grab a reference of it from the list of windows that you have in your application. (A key window is essentially the topmost visible view available within the window frame.) You then can simply add a sub-view to the movie player key window. Because the movie player is presented in a landscape mode, you have to transform your overlay view to match. Listing 10-11 shows how you do everything just mentioned in this paragraph in code.