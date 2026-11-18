# Ring us

Our contact form requires you to have an internet connection. Instead, you can ring us on 123-456-789.

Figure 13.6 The substitute page for the contact form while offline

Plenty of options are available to you with the application cache. Your app might be all on one page, or it might be spread across several pages so you need to consider which files to store and which files need Internet access.

There are some browser differences. IE9 does not support offline web applications fully; however, it appears to cache the initial page. CSS, and JavaScript fine and work offline, but this cache should not be relied upon. Chrome, Firefox, and Safari work as expected and show the fallback image and HTML page. Opera 11 shows the fallback image, but when connecting to the form, instead of showing the fallback page, it shows a connection error page.

# Application Cache API

When the browser reloads a page that has a manifest, it first checks to see whether there are any changes, and then if there are changes to the file, it does the update in the background. If you open a page with a manifest in Chrome, open the Developer Console, and refresh the page, you will see it returns the following:

```
Document was loaded from Application Cache with manifest http://website/13_3_cookbook.appcache
Application Cache Checking event
Application Cache NoUpdate event
```

If you change the manifest and refresh again, you will see more activity:

```
Document was loaded from Application Cache with manifest http://website/13_3_cookbook.appcache
Application Cache Checking event
Application Cache Downloading event
Application Cache Progress event (0 of 5) http://website/13_3_offline_style.css
Application Cache Progress event (1 of 5) http://website/13_3_calculation.js
Application Cache Progress event (2 of 5) http://website/13_3_form.html
Application Cache Progress event (3 of 5) http://website/13_3_offline_offline.html
Application Cache Progress event (4 of 5) http://website/connection-cross.gif
Application Cache Progress event (5 of 5)
Application Cache UpdateReady event
```

There are several events in the ApplicationCache object, as listed next. The browser provides by default the load event, but the application cache API gives you further options if you want to use them.

+   - checking: The browser is downloading the manifest for the first time or is looking for an update to the file.