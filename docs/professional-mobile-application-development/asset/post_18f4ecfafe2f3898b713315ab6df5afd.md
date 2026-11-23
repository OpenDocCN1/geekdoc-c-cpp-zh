
## MOBILE WEB APPS WITH HTML5

Mobile web apps can provide useful alternatives to native mobile apps. With a plethora of new tools harnessing the HTML5 and JavaScript capabilities of modern mobile browsers, dynamic web applications can stand up to any native app. It can take much less time for an experienced web developer to create a mobile web app that works across platforms than to develop the same app natively for the same variety of device platforms.

## What Exactly Is HTML5?

HTML5 is really just HTML5, and the evolving of the language for easier creation of web applications. Although some features and specifications are new, it is not meant to create a global shift to a "new" language. The goal of HTML5 is to create standards that are compatible across browsers and provide ways to develop web features using open source methods that previously required proprietary technologies. It aims to maintain backward compatibility, and not break current HTML web pages.

Whereas previous iterations of HTML and XHTML kept adding more strict syntax and less room for error, HTML5 scales back requirements, creating a more open environment for creating web pages. Starting with the doctype, HTML5 is overtly simple:

```
<!doctype html>
```

That's it. All you have to do to technically be using HTML5 is use this doctype, and it isn't likely to change anytime soon. Though HTML5 sounds like a version number, the compatibility factors guiding HTML5 mean that things like the doctype should become standard, and one less thing web developers have to worry about when making sure their websites and applications work for everyone.

HTML5 introduces many features that you can utilize in your mobile web apps to create a more native mobile web experience. At its core, HTML5 introduces new structural elements with more semantic meaning than `<div>`s:

- `<header>`: For a group of introductory aides. This is defined by content, not position, so you can have a `<header>` for your entire site and also a header within a blog post.
- `<nav>`: For major site navigation (not just groups of links). Again, could be used multiple times on a page.
- `<hgroup>`: To aid with document outlining, can be used to wrap multiple, subsequent headers (for example, an h1 title and h2 subtitle).
- `<section>`: Used to group semantically related content.
- `<article>`: For self-contained related content. (A rule of thumb: Think "Could this be an RSS item?")
- `<footer>`: Information about the footer's containing element (copyright, author). Like `<header>`, `<footer>` can be used for an entire site, or multiple elements within it.
- `<aside>`: A sidebar related to adjacent content (not just an unrelated side column).

These new structural elements create the base of any modern, semantically rich website or web application. To compete with a native app, you can use more advanced HTML5 features in a mobile web app, which are discussed in a little bit.

## And What Exactly Is a Mobile Web App?

Whereas a mobile website exists to improve the mobile functionality of an existing website, a mobile web app exists to perform a specific mobile function. A mobile web app should be more comparable to a native app than to a website. A web app cannot handle some functions, or might not have the capability to access the device to perform them. Some of the situations that would require a native application development include:

- Resource and graphic-intensive games
- Accessing the device camera, microphone, address book, or media library
- Apps to be sold through app markets for payment
- Sending push notifications
- Running as a background service

If the app doesn't need to do any of these things, creating the app on the web is a great option. When you decide to create a mobile web app, at its core you'll still be developing a mobile website. You can use many of the already-discussed techniques like adaptive images and media queries. Like a dedicated mobile website, a mobile web app will most likely be designed only for mobile phones and possibly tablets. You'll still be creating all of your HTML pages and can use media queries to target different orientations and screen sizes. Then, using HTML5 and JavaScript, you can add advanced functionality that more closely relates to a native app.

## How Do You Use HTML5 in a Mobile Web App?

If you're not looking for any of the aforementioned capabilities in your mobile app, then HTML5, CSS, and JavaScript might very well provide all the necessary tools to create a well-designed, full-fledged mobile web app. This section looks at some of the HTML5 features you can use to help you create native-like, mobile web apps.

## New Form Input Types

These HTML5 specifications are easy to understand, quick to implement, and a no-brainer to use right away. Instead of the basic `<input type="text">`, new input types can provide a streamlined experience in modern mobile browsers, and can also aid in form validation:

- `<input type="email">`: This markup tells browsers that they should accept the field entry only if a valid e-mail address format is followed. On iPhone, the device keyboard that is brought up for this field includes the at (@) and dot (.) symbols on the main screen, making it easier to quickly enter the correct information (see Figure 5-15). The keyboard on Android will not be modified, though.
- `<input type="url">`: This tells browsers to check for a valid web address format. A special keyboard with a ".com" button appears on iPhone; Android's keyboard remains the same.
- `<input type="tel">`: Although varying telephone number formats mean there's no validation added, this brings up a number keyboard screen on some mobile devices, including iPhone and Android (see Figure 5-16 for iPhone example).
- `<input type="number">`: Allows only numbers to be input, and shows numeric keyboards and number spinner controls on some devices and browsers.
- `<input type="date">`: The goal here is for browsers to provide native date pickers to replace JavaScript widgets, and standardize valid input formats.
- `<input type="time">`: Validates a 24-hour time input format.
- `<input type="datetime">`: Validates a precise date and time.
- `<input type="range">`: Renders a slider in some browsers.
- `<input type="search">`: Expects a search to be performed, and renders with a specific style in some browsers, like Safari.
- `<input type="color">`: Can provide a native browser color picker, although not well-supported by browsers yet.

![](img/a2ee65fa12dec630c30eee1873b57f84_174_0.png)

FIGURE 5-15: The specialized keyboard that is brought up on iPhones for <input type="email">

![](img/a2ee65fa12dec630c30eee1873b57f84_174_1.png)

FIGURE 5-16: The number pad keyboard that is brought up on iPhones for <input type="tel">

Backward compatibility is in full effect with these elements, so you don't have to worry about forms breaking in older browsers. If a browser doesn't recognize an input type, it just falls back to a regular text input field. There's no reason not to use these input types in a mobile web app to provide a better user experience.

New form attributes have also been introduced to help replace common JavaScript widgets:

- required: Can be placed on <textarea> and most input fields; browsers won't allow the form to be submitted if the field is empty.
- placeholder: Puts default text in the input box that automatically clears once the user's focus is on that field.
- min and max: Constrains the range of values that can be entered in a field, such as a number or date range.
- multiple: When used on an input type such as e-mail, allows multiple addresses to be added in a comma-separated format.
- step: When used on a spinner, can control the increment of options that are shown.

## Offline Storage

HTML5 offline storage provides a way to save data on the client side even when there is no Internet connection. Once data has been downloaded to the device, a manifest file can be used to cache files locally, such as options and actions the user made. When the Internet connection is restored the data can synchronize back to the server. Data cannot be downloaded from the server if the Internet connection is lost, but many aspects of a mobile web app experience can continue unchanged with offline storage. This is an important element for behaving more like a native mobile app, because many apps don't require an Internet connection to fully function.

## The Cache Manifest

A manifest tells the browser what it needs to store on its local cache. Once the browser has stored the files in its cache, the web app can continue to use the files when the user is offline. The manifest can also specify files that should not be cached, and provide fallbacks when assets are missing.

To get started, simply add the manifest attribute to the <html> element, and point it to the file containing your application manifest:

```
<html lang="en" manifest="/webapp.manifest">
```

Your manifest file must begin with a declaration of CACHE MANIFEST, which tells your browser that what follows is the source to a manifest file. Next, the files are listed within categories, also known as namespaces.

```
CACHE MANIFEST

CACHE:
index.html
myscripts.js
```
