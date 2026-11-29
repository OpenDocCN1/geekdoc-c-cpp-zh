
不要在不将其移至后台线程的情况下使用此类便捷方法（如配方 13-1 所示）。

虽然这些辅助方法快捷易用，但它们缺乏灵活性和控制能力，例如跟踪下载进度、暂停传输或设置安全凭据。对于需要完全控制和可配置性的常规下载，使用 NSURLSession 是首选方法。你可以使用一系列委托回调，或者使用便捷的基于块的处理器。

配方 13-2 侧重于更简单的基于块的方法。在你的会话上，使用接受完成处理程序的 NSURLSessionDownloadTask 工厂方法：

```objective-c
NSURLSessionDownloadTask *task =
    [session downloadTaskWithRequest:request
    completionHandler:^(NSURL *location,
    NSURLResponse *response,
    NSError *error) { // do something }];
```

下载完成后，完成处理程序会收到下载文件的位置、响应对象和错误对象。然后你可以处理下载的文件，或将其移动到更合适的位置。文件的初始位置是临时的；不应在处理程序之外使用该文件。

某些互联网提供商即使收到完全虚假的 URL，也会生成一个有效的网页。响应参数中返回的数据可帮助你确定何时发生这种情况。该参数指向一个 NSURLResponse 对象。它存储有关 URL 连接返回数据的信息。这些参数包括预期内容长度和建议文件名。如果预期内容长度小于零，这是一个很好的线索，表明提供商返回的数据与你的预期请求不匹配：

```objective-c
NSLog(@"response expects %d bytes:",
    response.expectedContentLength);
```

配方 13-2 允许使用三个预定义 URL 进行测试。其中一个下载短片（3 MB），另一个使用较大的电影（35 MB），最后一个虚假 URL 用于测试错误。这些电影来自互联网档案馆（http://archive.org），该网站提供了大量公共领域数据。

对于较大的电影，你可能希望仅允许通过非蜂窝连接进行访问。这可以使用 NSURLSessionConfiguration 对象进行配置：

```objective-c
NSURLSessionConfiguration *configuration =
    [NSURLSessionConfiguration defaultSessionConfiguration];
configuration.allowsCellularAccess = NO;
```

创建 NSURLSession 时传递此配置：

```objective-c
NSURLSession *session =
    [NSURLSession sessionWithConfiguration:configuration];
```

如配方 13-2 所示，带有完成处理程序的 NSURLSessionDownloadTask 不提供下载过程中的反馈。配方 13-3 通过使用稍微复杂但功能完备的委托机制来解决这个问题。

## 配方 13-2 简单下载

```objective-c
// Large Movie (35 MB)
#define LARGE_MOVIE @"http://www.archive.org/download/\
BettyBoopCartoons/Betty_Boop_More_Pep_1916_512kb.mp4"

// Short movie (3 MB)
#define SMALL_MOVIE @"http://www.archive.org/download/\
Drive-In-SaveFreeTV/Drive-In--SaveFreeTV_512kb.mp4"

// Fake address
#define FAKE_MOVIE \
@"http://www.idonotbelievethisisavalidurlforthiseexample.com"

// Current URL to test
#define MOVIE_URL [NSURL URLWithString:LARGE_MOVIE]

// Location to copy the downloaded item
#define FILE_LOCATION [NSHomeDirectory()\
stringByAppendingString:@"Documents/Movie.mp4"]

@interface TestBedViewController : UIViewController
@end

@implementation TestBedViewController
{
    BOOL success;
    MPMoviePlayerViewController *player;
}

- (void)playMovie
{
    // Instantiate movie player with location of downloaded file
    player = [[MPMoviePlayerViewController alloc]
    initWithContentURL:[NSURL fileURLWithPath:FILE_LOCATION]];
    [player.moviePlayer setControlStyle: MPMovieControlStyleFullscreen];
    player.moviePlayer.movieSourceType = MPMovieSourceTypeFile;
    player.moviePlayer.allowsAirPlay = YES;
    [player.moviePlayer prepareToPlay];

    // Listen for finish state
    [[NSNotificationCenter defaultCenter] addObserverForName:
    MPMoviePlayerPlaybackDidFinishNotification
    object:player.moviePlayer queue:[NSOperationQueue mainQueue]
    usingBlock:^(NSNotification *notification) {
        [[NSNotificationCenter defaultCenter] removeObserver:self
        name:MPMoviePlayerPlaybackDidFinishNotification
        object:nil];
        self.navigationItem.rightBarButtonItem.enabled = YES;
    }];
    [self presentMoviePlayerViewControllerAnimated:player];
}

// Perform an asynchronous download
-(void)downloadMovie:(NSURL *)url {
    // Turn on network activity indicator
    [UIApplication sharedApplication].networkActivityIndicatorVisible
    = YES;
    NSDate *startDate = [NSDate date];
    // Create a URL request with the URL to the movie
    NSURLRequest *request = [NSURLRequest requestWithURL:url];
    // Create a session configuration
    NSURLSessionConfiguration *configuration =
    [NSURLSessionConfiguration defaultSessionConfiguration];
    // Turn off cellular access for this session
    configuration.allowsCellularAccess = NO;
    // Create a session with the custom configuration
    NSURLSession *session =
    [NSURLSession sessionWithConfiguration:configuration];
    // Create a download task with the block-based convenience
    // handler to fetch the data
    NSURLSessionDownloadTask *task =
    [session downloadTaskWithRequest:request
    completionHandler:^(NSURL *location,
    NSURLResponse *response, NSError *error) {
    // Turn off the network activity indicator
    [UIApplication sharedApplication]
    .networkActivityIndicatorVisible = NO;
    // Upon an error, reset the UI and abort.
    if (error) {
        self.navigationItem.rightBarButtonItem.enabled = YES;
        NSLog(@"Failed download.");
        return;
    }

    // Copy temporary file
    [[NSFileManager defaultManager] copyItemAtURL:location
    toURL:[NSURL fileURLWithPath:FILE_LOCATION]
    error:&error];

    NSLog(@"Elapsed time: %0.2f seconds.",
    [[NSDate date] timeIntervalSinceDate:startDate]);

    // Play the movie
    [self playMovie];
    ]};

    // Begin the download task
    [task resume];
}

// Respond to the user's request to play movie
-(void)action
{
    self.navigationItem.rightBarButtonItem.enabled = NO;

    // Stop any existing movie playback
    [player.moviePlayer stop];
    player = nil;

    // Remove any existing data
    if ([[NSFileManager defaultManager] fileExistsAtPath:FILE_LOCATION])
    {
        NSError *error;
        if ([[NSFileManager defaultManager]
        removeItemAtPath:FILE_LOCATION error:&error])
        NSLog(@"Error removing existing data: %@",
        error.localizedFailureReason);
    }

    // Fetch the data
    [self downloadMovie:MOVIE_URL];
}

- (void)loadView
{
    self.view = [[UIView alloc] init];
    self.view.backgroundColor = [UIColor whiteColor];
    self.navigationItem.rightBarButtonItem =
        BBButtonItem(@"Play Novel", #selector(action));
}
@end
```

## 获取此配方的代码

要查找此配方的完整示例项目，请将浏览器指向 https://github.com/erica/iOS-7-Cookbook，然后转到第 13 章的文件夹。

## 配方：带反馈的下载

NSURLSession 提供的基于块的工厂方法会创建带有便捷完成处理程序的任务。任务完成后，你可以处理数据并继续。虽然这些方法简单易用，但有时你可能需要在下载或上传过程中进行更多交互。NSURLSessionDelegate 及其一系列子协议为你的任务提供了更多访问权限和可配置性。这些子协议包括对父级 NSURLSession 相关委托方法的支持，以及特定于常规任务、数据任务或下载任务的回调。

这些委托提供有关会话和任务进度或状态的相应数据。你的 NSURLSession 对象维护一个单一的通用委托对象，该对象将响应任何会话回调以及可能的任务回调。这乍看起来可能有点奇怪，但要意识到，无论你将哪个委托分配给 NSURLSession 对象，它都负责响应会话和相应任务的委托方法。

要监视下载任务的状态，请实现 URLSession:downloadTask:didWriteData:totalBytesWritten:totalBytesExpectedToWrite: 委托方法。totalBytesWritten（已传输的总字节数）和 totalBytesExpectedToWrite（预期要传输的字节数）提供了充足的信息，可在用户界面中创建进度指示器。你也可以直接查询下载任务上的 countOfBytesReceived 和 countOfBytesExpectedToReceive 属性。注意这些方法签名中 written 和 received 的用法有些令人困惑；它们都指已传输的字节，应该可以互换。

通过将已传输的字节数除以预期要传输的字节数，你可以推导出有用的状态字符串，并计算可传递给 UIProgressView 的百分比：

```objective-c
int64_t kilobytesReceived =
downloadTask.countOfBytesReceived / 1024;
int64_t kilobytesExpected =
downloadTask.countOfBytesExpectedToReceive / 1024;
```
