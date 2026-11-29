The subclasses of NSURLSessionTask provide similar functionality, with a few important differences. Data tasks provide a general-purpose base class, supporting both the sending and receiving of data from memory. Upload tasks are identical to data tasks (they are actually a subclass of NSURLSessionDataTask) but with an additional delegate call for status and the ability to be used in the background transfer functionality (see Recipe 13-5). Download tasks store the incoming data directly to a file and allow the resumption of a cancelled or failed download.

# NSURLSession

In the new URL Loading System, sessions maintain the current configuration and serve as the factory for creating tasks. These long-lived objects are intended to be active over multiple network tasks. When creating a session, you can use the class constructors to retrieve the default session or create a custom session. The primary difference is that the default session uses a shared configuration (actually the same shared stack that the legacy NSURLConnection uses), whereas the custom session can be configured with your own customized, private configuration.

NSURLSession also maintains the single delegate that is used for callbacks from the entire stack of session classes, as shown in Figure 13-1 (right). This includes NSURLSessionDelegate, NSURLSessionTaskDelegate, NSURLSessionDataTaskDelegate, NSURLSessionDownloadTaskDelegate, and NSURLSessionUploadTaskDelegate. Delegate usage is addressed further in Recipe 13-3.

When you are done with a session, be sure to invalidate it with invalidateAndCancel, canceling outstanding tasks immediately, or finishTasksAndInvalidate, which returns and waits for the last task to complete. After the tasks have been cancelled or finished, references to the delegate objects and callbacks will be severed and released. You cannot use a session object again once it’s invalidated.

# Recipe: Simple Downloads

Many classes provide convenience methods that allow you to request data from the Internet, wait until that data is received, and then move on to the next step in the application. The following snippet is both synchronous and blocking:

+   - [UIImage imageFromURLString:(NSString *)urlString

```
{
    // This is a blocking call
    return [UIImage imageWithData:NSData
    dataWithContentsOfURL:[NSURL URLWithString:urlString]];
}
```

You will not return from this method until all the data is received. If the connection hangs, so will your app. The iOS system watchdog will summarily terminate your app if it blocks the main thread for too long; it won’t just hang forever.