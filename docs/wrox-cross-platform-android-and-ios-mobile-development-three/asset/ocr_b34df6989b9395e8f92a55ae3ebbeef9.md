# LISTING 11-10: Creating an application music player

```
var musicPlayer = MPMusicPlayerController.ApplicationMusicPlayer;
musicPlayer.SetQueue(MPMediaQuery.songsQuery);
musicPlayer.Play();
```

# LISTING 11-11: Creating an iPod music player

```
var musicPlayer = MPMusicPlayerController.iPodMusicPlayer;
musicPlayer.SetQueue(MPMediaQuery.songsQuery);
musicPlayer.Play();
```

The NowPlayingItem property provides information on the current item that is playing. You can use this property to show information on the screen. To do this, you use the ValueForProperty method and pass in an MPMediaItemProperty property:

```
MusicPlayer.NowPlayingItem.ValueForProperty(MPMediaItemProperty.Title);
```

This returns an NSObject, so you may need to cast it to the appropriate type such as an NSString for an album title or an MPMediaItemArtwork for artwork from an album. To display the artwork for the currently playing item, you need to create a UIImageView for the artwork to sit in. For this example my UIImageView is called albumArtworkView. This can be created either within Interface Builder or in code. Once the image view is in place, you can pull the image from the artwork media item in the NowPlayingItem and set the Image property on your UIImageView to the newly created artwork. Listing 11-12 shows setting the album artwork in code.

# LISTING 11-12: Setting the album artwork image

```
var albumArtwork = (MPMediaItemArtwork)
MusicPlayer.NowPlayingItem.ValueForProperty(MPMediaItemProperty.Artwork);

if(albumArtwork != null)
{
    var imageSize = new PointF(albumArtworkView.Frame.Width,
                                     albumArtworkView.Frame.Height);

    UIImage albumArtworkImage = albumArtwork.ImageWithSize(imageSize);
    albumArtworkView.Image = albumArtworkImage;
}
else
{
    // No artwork so use a placeholder image.
    // Make sure the file is included in the project and
    // the build action is set to "Content"
    albumArtworkView.Image = UIImage.FromFile("emptyArtwork.png");
}
```