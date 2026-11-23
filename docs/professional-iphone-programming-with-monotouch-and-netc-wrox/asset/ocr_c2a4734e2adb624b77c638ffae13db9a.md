Hopefully you will be familiar with using notifications by now and using notifications with the MPMusicPlayerController is very similar to the way other notifications work. One difference you may notice in the preceding listing is that you need to explicitly begin and end notifications whereas other notifications start automatically when you add and remove an observer. Line 27 shows BeginGeneratingPlaybackNotifications being called and line 39 shows EndGeneratingPlaybackNotifications being called to stop observers from being called.

At the moment you're still just playing all the songs on the device. This isn't really useful, so you'll want to programmatically filter down the music that's playing. You should note that there are other convenient predefined media queries to use aside from the songs query. To do this you'll create your own MPMediaQuery using the MPMediaPropertyPredicate filters. Because not all media item properties are allowed as a filter, you also should check whether or not the media item you are filtering against can actually be filtered. For example, you cannot filter against the artwork media item property. Listing 11-14 shows how to filter the iPod music collection by a media item property.

# LISTING 11-14: Creating a media query

```
var musicPlayer = MPMusicPlayerController.iPodMusicPlayer();
var mediaQuery = new MPMediaQuery();
if (MPMediaItem.CanFilterByProperty(MPMediaItemProperty.Artist))
{
    var artistFilter = MPMediaPropertyPredicate.CreateWithValue(
        new NSString("Mew"), MPMediaItemProperty.Artist);
    mediaQuery.AddFilterPredicate(artistFilter);
}
if (MPMediaItem.CanFilterByProperty(MPMediaItemProperty.AlbumTitle))
{
    var albumFilter = MPMediaPropertyPredicate.CreateWithValue(
        new NSString("Prengers"), MPMediaItemProperty.AlbumTitle);
    mediaQuery.AddFilterPredicate(albumFilter);
}
musicPlayer.SetQueue(mediaQuery);
musicPlayer.Play();
```

Listing 11-14 shows how you would use the AddFilterPredicate method to filter down the MediaQuery of all the songs in your iTunes library. You may want to change the artist “Mew” and the album name “Prengers” to an artist and album that you have in your iTunes collection. To filter the MediaQuery we first create a MPMediaPropertyPredicate by providing the value you want to filter down on (in the first predicate the example uses “Mew”) and the property type of the media (in this case MPMediaItemProperty is Artist). After the MPMediaPropertyPredicate is populated, you then add the predicate to the MediaQuery with AddFilterPredicate and continue to use MediaQuery as you have done previously. This then gets you back the filtered list of media items.

As you saw with the Address Book functionality, there was a useful picker control to allow the easy selection of a person using a familiar interface. With the iPod functionality there is a media picker,