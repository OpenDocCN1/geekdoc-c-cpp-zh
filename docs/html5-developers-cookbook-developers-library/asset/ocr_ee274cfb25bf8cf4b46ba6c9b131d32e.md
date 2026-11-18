# Notification Permissions

Since the Notification API is able to display pop-ups of any nature on the user’s screen at any time, there is a natural concern over security and unwanted advertising content. The Notification API thus includes a permission system by which a user must first be asked whether they want to allow or deny notifications for a particular origin. When permission is requested from the user, a drop-down bar or similar method will be used by the particular browser to ask the user for permission, as shown in Figure 13.7.

Note that the request for permission can be displayed only from an intentional user action, such as clicking a button or link. Requesting permission when a page loads will have no effect, and the permission request will not be displayed to the user for security purposes.

It is also important to realize that permission for notifications is set by origin, not by page. So, if a user denies notifications for one of your pages, then notifications will be denied for the entire domain. If permission has not been provided by the user and you create a notification, the notification will not fail but will also not be displayed. In the final recipe of this chapter, you will see how to check what the current “permission level” is by the user for the domain.

# Browser Compatibility

Table 13.3 shows the version of each browser that supports the Notification API. Note, however, that the Notification API is implemented using WebKit because the general specification is in draft. It is expected that the release specification will have a notification method without leveraging WebKit.

| Browser | Version |
|---|---|
| Android | - |
| Chrome | 10.0+ |
| Firefox | - |
| Internet Explorer | - |
| iOS Safari | - |
| Opera | - |
| Safari | - |

![](bbox=[0.07, 0.84, 0.85, 0.88])

Figure 13.7 Chrome notification permission request bar