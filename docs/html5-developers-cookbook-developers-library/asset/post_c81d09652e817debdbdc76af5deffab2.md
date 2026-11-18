

![](img/cb29a75fb3c38f9caf4e6aa4d9216b2c_365_0.png)

## Figure 13.3 Permission request for application caching

## Referencing a Manifest File

It is easy for the browser to reference the manifest file; simply add the manifest attribute to the html element, with the name of your manifest file (.appcache), as follows:

```html
<!DOCTYPE html>
<html manifest="application.appcache">
<head>
</head>
<body>
</body>
</html>
```

> **Note**
> Any file (.html, .php, and so on) referenced in the manifest file will be downloaded and cached.

Your web server might not know what to do with an .appcache file, so you might need to add the MIME type to your server. You can do this via IIS, or if you're using Apache, use the following code on your server:

```
AddType text/cache-manifest .appcache
```

## BEGINNER RECIPE:

## Creating a Manifest File

You do not need any special software to create the manifest file; you can use any basic text editor such as Notepad. Save the file as xxx.appcache. At the top of the file, you must include the following:

```
CACHE MANIFEST
```

> **Note**
> We suggest not creating the manifest file until you finish your app or website, because you don't want to store unfinished files as they may disrupt development. Clearing or refreshing the cache isn't as straightforward as refreshing the page (we'll cover this later in the chapter).

From here, you can just start listing files that want to be stored, as shown here:

```
CACHE MANIFEST
css/main.css
js/jquery.js
images/logo.png
```

That should be all you need. If you created an HTML page and included a manifest file listing files, as in the previous listing, then after visiting the page while online, the page and supporting files will be cached. If you then disconnect your Internet connection and refresh the page, the page will display normally. Files listed in the manifest can be either relative or absolute addressed.

But there is more you can do. You can split the manifest file into three sections: CACHE, FALLBACK, and NETWORK:

- CACHE: Files that should be cached on the client browser device for use when the Internet connection is not available
- FALLBACK: A list of files and their replacements when a connection is not available to the Internet
- NETWORK: Files that require a connection only and should not be cached

## CACHE

The CACHE section is basically the same as in the previous example. Files listed like those in the previous example or with a CACHE heading are “explicit” and will be downloaded and cached on the browser. They can include files stored externally, but you cannot use wildcards when caching files, so css/* will not work.

> **Warning**
> Do not cache the manifest itself in the cache because it will be nearly impossible to inform the browser of a new manifest.

## FALLBACK

The FALLBACK section of the manifest is incredibly useful and can act as a way of detecting whether the user is online or offline. Using FALLBACK, you can tell the browser what file to use if a specific file is unavailable because of the user being offline. For example, if you had a large CSS file that was not necessary for offline use, then you could omit the file from the CACHE section and instead use FALLBACK, as shown here:

```
CACHE MANIFEST
FALLBACK:
online.css offline.css
```

So, in this example, if the user is offline but the HTML page calls online.css, the manifest file will tell the browser to switch to offline.css (note the files are separated by a space), which has been cached. Handy, isn’t it? This is restricted not just to CSS files but could work for images, JavaScript files, HTML pages, and even movie clips. Just put each declaration on a new line.

With FALLBACK, you can use a wildcard technique. So if you wanted all files to have a fallback, you could use the following:

```
//offline.html
```

So, if the user is offline, all files after the slash, such as /page1.html, will be shown offline.html instead. Remember, though, once a file, such as page1.html, has been opened and it references the manifest file, then it will be downloaded and available offline.

You could go further with FALLBACK and offer certain directories or just HTML pages as a generic fallback:

```
/*js /offline.js */
html /offline.html
```

## NETWORK

The NETWORK section tells the browser which files are available only with a connection, and it stops these files from being downloaded. Usually resources that go in this section are resources that require a database or server connection, such as a login page:

```
CACHE MANIFEST
NETWORK:
login.aspx
```

## Updating the Cache via the Manifest

When the browser sees the manifest file for the first time, it downloads the files in the list, and it will not refresh the cache until you force it. You can do this via the API, which will be covered later; by clearing the browser cache (Firefox has the option of deleting a manifest on a site-by-site basis; select Firefox > Options > Advanced); or by updating the manifest file. Updating a file that is listed in the manifest will not force an update; you must make a change to the manifest itself. An easy way of doing this, rather than adding or deleting resources, is to leave or update a comment. You can make comments in the file by starting the line with a hash (#), as shown in the following example. Comments must be on their own line.

```
CACHE MANIFEST
# v1.0 - 06.28.2011
CACHE:
magic.js
style.css
```

Refreshing the cache can be as simple as just updating a comment.

## BEGINNER RECIPE: Using Web Pages Offline

You have read the logic, so now you'll see an example. In this web application, you will create a simple multiplication of two numbers provided and allow the user to use a 'contact us' type of form if online. If the user is offline, then you will fall back to a static page with contact information. In this recipe, you will have the following:

- Three HTML pages
- One JavaScript file
- Two CSS files
- Two images

On the first HTML page are two input fields (the new HTML5 input type, of course), and the button will multiple the two numbers together (there is no validation in this example). When the submit button is fired, the result will display, and there will be an option to contact a fictitious company with your results via a contact form. However, the contact form will display only if there is a connection, so you will offer a FALLBACK option, which is a page that simply has a telephone number on it.

Also in the app you have a CSS file that has some layout styles and then a separate CSS file that loads a pretty font (for example, it could coming from a web font service). You want this pretty font to display only if the user is online.

Finally, an image will simply tell you whether the user is online (a check mark graphic) or not (an X graphic).

Listing 13.3 shows the HTML for this application, and Listing 13.4 shows the manifest file. You can see it in action in Figure 13.4.

## Listing 13.3 HTML to Display the Calculation Form

```html
<!DOCTYPE html>
<html manifest="13_3_cookbook.appcache">
<head>
<meta charset="utf-8">
<title>Offline<title>
<script src="13_3_calculation.js"></script>
<link rel="stylesheet" href="13_3_offline_style.css" />
<link rel="stylesheet" href="13_3_offline_style2.css" />
</head>
<body>
<h1>Submit a calculation</h1>
<label for="first">First label</label>
<input required type="number" id="first" name="first" />
<label for="second">Second label</label>
<input required type="number" id="second" name="second" />
<input type="submit" onclick="calculate()" value="Calculate" />
<div id="resultHolder">
<h2>Your result is <span id="result"></span></h2>
<p>Now you have your result, you can <a href="13_3_offline_contact.html">contact us</a></p>
</div>
<img src="connection-tick.gif" width="50" height="50" alt="" />
</body>
</html>
```

## Submit a calculation

![](img/cb29a75fb3c38f9caf4e6aa4d9216b2c_369_0.png)

Figure 13.4 Output for submitting a calculation while online

## Listing 13.4 Manifest for the Calculation App

```
CACHE MANIFEST
# Version 1.0

CACHE:
13_3_calculation.js
13_3_offline_style.css

NETWORK:
13_3_offline_style2.css

FALLBACK:
connection-tick.gif connection-cross.gif
13_3_offline_contact.html 13_3_offline_offline.html
```

If you try this example while online, you will see the pretty Comic Sans font and the check mark graphic (see Figure 13.4), but if you then go offline and refresh, the app has no font assigned, and the X graphic is showing (see Figure 13.5). If you complete the calculation and attempt to access the contact form, you will instead see the “Ring us” page shown in Figure 13.6.

## Submit a calculation

![](img/cb29a75fb3c38f9caf4e6aa4d9216b2c_369_1.png)

Figure 13.5 Output for submitting a calculation while offline

