When the trimmed movie is complete, save it to the central media library. Recipe 8-5 does so in the export session’s completion block.

# Recipe 8-5 Trimming Video with AV Foundation

```
-(void)trimVideo:(NSDictionary *)info
{
    // retrieve video URL
    NSURL *mediaURL =
    info[UIImagePickerControllerMediaURL];
    AVURLAsset *asset =
    [AVURLAsset URLAssetWithURL:mediaURL options:nil];  //
    // Create the export range
    CMTime startTime =
    CMTimeMakeWithSeconds(6, 1);
    CMTime endTime =
    CMTimeMakeWithSeconds(editingEnd, 1);
    CMTimeRange exportRange =
    CMTimeRangeFromTimeToTime(startTime, endTime);
    // Create a trimmed version URL: file:originalpath-trimmed.mov
    NSString *urlPath = mediaURL.path;
    NSString *extension = urlPath.pathExtension;
    NSString *base = [urlPath stringByDeletingPathExtension];
    NSString *newPath = [NSString stringWithFormat:
    @"%@-trimmed.%@", base, extension];
    NSURL *fileURL = [NSURL fileURLWithPath:newPath];
    // Establish an export session
    AVAssetExportSession *session =
    [[AVAssetExportSession alloc]
    initWithAsset:asset
    presetName:AVAssetExportPresetMediumQuality];
    session.outputURL = fileURL;
    session.outputFileType = AVFileTypeQuickTimeMovie;
    session.timeRange = exportRange;
    // Perform the export
    [session exportAsynchronouslyWithCompletionHandler:^{
    if (session.status ==
    AVAssetExportSessionStatusCompleted)
    {
    [self saveVideo:fileURL];
    } else if (session.status ==
```