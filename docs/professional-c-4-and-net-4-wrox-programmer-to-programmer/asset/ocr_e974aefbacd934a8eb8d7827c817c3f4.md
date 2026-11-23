```
else
{
    if (el.UpdateAvailable)
    {
        text1.Text =
            "Update successful and will be used with the next start";
    }
}
App.Current.CheckAndDownloadUpdateAsync();
```

Running the application — first in the browser — you can click the Install button, which opens the dialog shown in Figure 38-7. The user can choose to have an application shortcut available in the start menu and on the desktop. After installation, the application can also be started out of browser.

![](bbox=[0.57, 0.22, 0.93, 0.35])

After you make some changes in the Silverlight project, you can check for updates by clicking the Update button. To get rid of the application, click the right mouse button to open the context menu and remove the application.

# SUMMARY

In this chapter, you've seen the rich Silverlight framework, which includes a subset of the functionality of WPF applications and also some enhancements based on the functionality needed for applications running on the Web.

You've seen how to create Silverlight projects and how they differ from WPF, and how to integrate with the browser, run Silverlight applications out of the browser, and use networking features to access resources on the server.

In the next chapter, you read about a traditional technology for user interfaces: Windows Forms.