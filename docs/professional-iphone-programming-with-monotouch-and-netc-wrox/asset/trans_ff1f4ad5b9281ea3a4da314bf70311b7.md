

### 清单 11-10：创建应用程序音乐播放器

```
var musicPlayer = MPMusicPlayerController.ApplicationMusicPlayer;
musicPlayer.SetQueue(MPMediaQuery.songsQuery);
musicPlayer.Play();
```

### 清单 11-11：创建 iPod 音乐播放器

```
var musicPlayer = MPMusicPlayerController.iPodMusicPlayer;
musicPlayer.SetQueue(MPMediaQuery.songsQuery);
musicPlayer.Play();
```

NowPlayingItem 属性提供当前正在播放项目的信息。你可以使用此属性在屏幕上显示信息。为此，你使用 ValueForProperty 方法并传入一个 MPMediaItemProperty 属性：

```
MusicPlayer.NowPlayingItem.ValueForProperty(MPMediaItemProperty.Title);
```

这将返回一个 NSObject，因此你可能需要将其强制转换为适当的类型，例如用于专辑标题的 NSString 或用于专辑封面的 MPMediaItemArtwork。要显示当前播放项目的封面，你需要创建一个 UIImageView 来容纳封面。在本示例中，我的 UIImageView 名为 albumArtworkView。它可以在 Interface Builder 中创建，也可以在代码中创建。一旦图像视图就位，你就可以从 NowPlayingItem 中的封面媒体项目提取图像，并将你 UIImageView 的 Image 属性设置为新创建的封面。清单 11-12 演示了如何在代码中设置专辑封面。

### 清单 11-12：设置专辑封面图片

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

你可能会意识到，当新歌曲开始播放时，UI 仍然显示旧的曲目信息且不会更新。为解决此问题，你可以使用通知，在播放器状态更改时（例如从播放切换到暂停）以及有新歌曲播放时向你提供信息，以便你更新曲目信息。这样，你可以在需要时随时更新 UI。你可以将 NSObject 观察者（这些观察者监听来自音乐播放器的某些通知）声明为类变量；这样可以更轻松地添加和移除它们，因此你不会多次监听同一通知。清单 11-13 演示了如何添加观察者来监听这些通知。

![](img/8b5a616556444d23bb432b7d662a9d57_279_0.png)

### 清单 11-13：将通知与音乐播放器配合使用

```
NSObject NowPlayingItemChanged, PlaybackStateChanged;
MPMusicPlayerController MusicPlayer;

public override void ViewDidLoad()
{
    base.ViewDidLoad();

    var center = NSNotificationCenter.DefaultCenter;

    var nowPlayingNotification =
        "MPMusicPlayerControllerNowPlayingItemDidChangeNotification";
    NowPlayingItemChanged = center.AddObserver(nowPlayingNotification,
        (notification) =>
        {
            Console.WriteLine("Update UI with Now Playing Info");
        });

    var playbackStateNotification =
        "MPMusicPlayerControllerPlaybackStateDidChangeNotification";
    PlaybackStateChanged = center.AddObserver(playbackStateNotification,
        (notification) =>
        {
            Console.WriteLine("Update UI with Playback State: " +
                MusicPlayer.PlaybackState);
        });

    MusicPlayer = MPMusicPlayerController.iPodMusicPlayer;
    MusicPlayer.SetQueue(MPMediaQuery.songsQuery);
    MusicPlayer.BeginGeneratingPlaybackNotifications();
    MusicPlayer.Play();
}

public override void ViewWillDisappear (bool animated)
{
    base.ViewWillDisappear(animated);

    NSNotificationCenter.DefaultCenter.RemoveObserver(NowPlayingItemChanged);
    NSNotificationCenter.DefaultCenter.RemoveObserver(PlaybackStateChanged);

    MusicPlayer.EndGeneratingPlaybackNotifications();
    MusicPlayer.Dispose();
}
```

希望到现在你已经熟悉使用通知，而将通知与 MPMusicPlayerController 配合使用与其他通知的工作方式非常相似。你在前一个清单中可能注意到的一个区别是，你需要显式地开始和结束通知，而其他通知在添加和移除观察者时会自动开始。第 27 行显示正在调用 BeginGeneratingPlaybackNotifications，第 39 行显示正在调用 EndGeneratingPlaybackNotifications 以防止观察者被调用。

目前你仍然只是在播放设备上的所有歌曲。这并不十分有用，因此你希望以编程方式筛选正在播放的音乐。你应该注意，除了歌曲查询之外，还有其他方便的预定义媒体查询可供使用。为此，你将使用 MPMediaPropertyPredicate 筛选器创建自己的 MPMediaQuery。因为并非所有媒体项目属性都允许用作筛选条件，你还应检查正在筛选的媒体项目是否实际上可以被筛选。例如，你不能针对封面媒体项目属性进行筛选。清单 11-14 演示了如何按媒体项目属性筛选 iPod 音乐集合。

### 清单 11-14：创建媒体查询

```
var musicPlayer = MPMusicPlayerController.iPodMusicPlayer;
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

清单 11-14 演示了如何使用 AddFilterPredicate 方法筛选 iTunes 库中所有歌曲的 MediaQuery。你可能希望将艺术家“Mew”和专辑名“Prengers”更改为你 iTunes 集合中拥有的艺术家和专辑。要筛选 MediaQuery，我们首先通过提供要筛选的值（在第一个谓词中，示例使用“Mew”）和媒体的属性类型（在此例中，MPMediaItemProperty 为 Artist）来创建一个 MPMediaPropertyPredicate。在 MPMediaPropertyPredicate 填充后，你再使用 AddFilterPredicate 将谓词添加到 MediaQuery，并像以前一样继续使用 MediaQuery。这样你就能得到筛选后的媒体项目列表。

如你在通讯录功能中所见，有一个有用的选择器控件，允许使用熟悉的界面轻松选择一个人。在 iPod 功能中，有一个媒体选择器，允许你提供 iPod 音频选择的默认用户界面。清单 11-15 演示了如何创建选择器。

```
using (MPMediaPickerController mediaPicker = new MPMediaPickerController())
{
    mediaPicker.AllowsPickingMultipleItems = true;
    mediaPicker.ItemsPicked += delegate(object sender,
        ItemsPickedEventArgs e)
    {
        if(e.MediaItemCollection != null)
        {
            foreach(var item in e.MediaItemCollection.Items)
            {
                Console.WriteLine ("Title: " +
                    item.ValueForProperty(MPMediaItemProperty.Title));
            }
        }
        mPlayer.SetQueue(MPMediaQuery.songsQuery);
        mPlayer.Play();
        Console.WriteLine ("Hiding media picker.");
        this.NavigationController.DismissModalViewControllerAnimated(true);
    });
    Console.WriteLine ("Presenting media picker");
    this.NavigationController.PresentModalViewController(mediaPicker, true);
}
```

使用 ItemsPicked 回调允许你获取用户选定的歌曲集合列表。在这里，我们能够将其直接发送到音乐播放器进行播放；不过，你也可以存储此信息并稍后重复使用。

## 与 Objective-C 交互

尽管你可以使用 C# 和 .NET 通过 MonoTouch 编写 iPhone 应用程序，但有许多 Objective-C 第三方库你可能希望在应用程序中使用。要更好地了解 Objective-C 和使用 MonoTouch，请阅读第 14 章，这应该能帮助你完成本节。然而，在直接了解如何在应用程序中使用 Objective-C 库之前，你需要查看使你能够做到这一点的命名空间。本节中的示例将使用分析库“Flurry™（“Flurry”）”。

### MonoTouch.Foundation

MonoTouch.Foundation 命名空间包含 Cocoa API 中核心 Objective-C 类型的所有重要绑定。最熟悉的类型是 NSObject 类型，几乎所有非 .NET 对象都将其用作基类。本章中大量使用的另一个示例是

