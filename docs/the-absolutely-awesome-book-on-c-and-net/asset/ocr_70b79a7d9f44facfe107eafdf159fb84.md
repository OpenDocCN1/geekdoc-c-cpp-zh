e.g. you are not blocking the UI thread in a desktop application.

The deadlock in the above example would not happen if DoSomeLengthyStuffAsync did not require to be continued on the UI thread where it was running before the asynchronous call. In this case, it would not matter that this thread was busy waiting for it to complete, and the execution could continue on another thread. Once completed, the constructor execution could continue as well.

As it turns out, there is a way to achieve this when awaiting asynchronous calls – by invoking ConfigureAwait(false) on the returned Task before awaiting it:

```
await SomeOtherLengthyStuffAsync().
ConfigureAwait(continueOnCapturedContext: false);
```

This modification would avoid the deadlock, although the problem of the synchronous call in the constructor blocking the UI thread until it completes, would remain.

While allowing continuation on a different thread in the above example might not be the best approach, there are scenarios in which it makes perfect sense. Continuing execution on the originating thread affects performance, and as long as you are sure that none of the code after the call to the awaited asynchronous method needs the original execution context to be restored, disabling it will make your code run faster.

You might wonder - which code requires the context to be restored? This depends on the type of the application:

+   • In user-interface based applications (Windows Forms, WPF and UWP), any code that interacts with user interface components must run on the UI thread.

+   • In web applications (ASP.NET and ASP.NET Core), a thread pool thread with the calling context restored is required for any code accessing the request context or authentication information.

When you are unsure, you can use the following rule of thumb, which works fine in most cases:

+   • Code in reusable class libraries can safely disable context restoration.

+   • Application code should keep the default continuation on the originating thread – just to be on the safer side.