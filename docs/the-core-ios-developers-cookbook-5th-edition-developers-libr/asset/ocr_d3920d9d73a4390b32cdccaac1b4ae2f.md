# Recipe: Posting Social Updates

The Social framework offers a unified API for integrating applications with social networking services. The framework currently supports Facebook, Twitter, and the China-based Sina Weibo and Tencent Weibo. As with mail and messaging, start by testing whether the service type you want to support is supported:

```
[SLComposeViewController isAvailableForServiceType:SLServiceTypeFacebook]
```

If it is, you can create a composition view controller for that service:

```
SLComposeViewController *fbController = [SLComposeViewController composeViewControllerForServiceType:SLServiceTypeFacebook];
```

You customize a controller with images, URLs, and initial text. Recipe 8-9 demonstrates the steps to create the interface shown in Figure 8-5.

Note

With the introduction of SLComposeViewController in iOS 6, the original TWTweetComposeViewController introduced in iOS 5 was deprecated. While the APIs are nearly identical, the deprecated version has quirks worth avoiding. Use the SLComposeViewController variant when Twitter sharing is needed.

![](bbox=[0.3, 0.47, 0.65, 0.9])

Figure 8-5 Composing Twitter messages.