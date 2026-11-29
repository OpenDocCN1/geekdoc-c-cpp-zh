```
- (void)URLSession:(NSURLSession *)session
downloadTask:(NSURLSessionDownloadTask *)downloadTask
didFinishDownloadingToURL:(NSURL *)location
{
    NSInteger index =
    [self movieDownloadIndexForDownloadTask:downloadTask];
    if (index < 0) return;
    MovieDownload *movieDownload = movieDownloads[index];

    // Copy temporary file
    NSError *error;
    [[NSFileManager defaultManager] copyItemAtURL:location
    toURL:[NSURL fileURLWithPath:[movieDownload localPath]]
    error:&error];
}
```

```
// Handle task completion
- (void)URLSession:(NSURLSession *)session
task:(NSURLSessionTask *)task
didCompleteWithError:(NSError *)error
{
    if (error) {
    NSLog(@"Task %@ failed: %@", task, error);
    }

    // Update UI
    [progressBarView setProgress:0 animated:NO];
    self.navigationItem.title = @"";
    downloading = NO;

    // This method is called after didFinishDownloadingToURL
    // Task state is up-to-date and reflects completion.
    [self.tableView reloadData];
}
```

```
- (void)URLSession:(NSURLSession *)session
downloadTask:(NSURLSessionDownloadTask *)downloadTask
didResumeAtOffset:(int64_t)fileOffset
expectedTotalBytes:(int64_t)expectedTotalBytes
{
    // Required delegate method
}
```

```
// Handle progress update from the task
- (void)URLSession:(NSURLSession *)session
downloadTask:(NSURLSessionDownloadTask *)downloadTask
didWriteData:(int64_t)bytesWritten
totalBytesWritten:(int64_t)totalBytesWritten
```