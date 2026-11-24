![](bbox=[0.15, 0.06, 0.83, 0.39])

# # Media As Well

So far you've seen greetings in text and bitmaps. The HelloAudio project plays an audio greeting from a file on my website. I made the recording using the Windows 8 Sound Recorder application, which automatically saves in WMA format. The XAML file looks like this:

```
Project: HelloAudio | File: BlankPage.xaml (excerpt)
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
<MediaPlayer Source="http://www.charlespetzold.com/pw6/AudioGreeting.wma"
VerticalAlignment="Center" />
</Grid>
```

The MediaPlayer class derives from Control and has its own built-in user interface that automatically fades out until you brush your mouse or finger across it. Alternatively you can use MediaElement for playing sounds. MediaElement is a FrameworkElement derivative that has no user interface of its own, although it provides enough information for you to build your own.

You can use MediaPlayer or MediaElement for playing movies. The HelloVideo program plays a video from my website:

```
Project: HelloVideo | File: BlankPage.xaml (excerpt)
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
<MediaPlayer Source="http://www.charlespetzold.com/pw6/VideoGreeting.wmv" />
</Grid>
```