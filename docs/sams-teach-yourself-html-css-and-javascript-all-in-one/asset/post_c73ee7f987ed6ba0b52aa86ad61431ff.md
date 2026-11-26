
This document starts with two `<script>` tags to include the library's files. The effects are triggered by the event handlers defined for each of the six buttons. The `<div>` section at the end defines the test element that will be used to demonstrate the effects.

To try this example, make sure the prototype.js and effects.js files from Script.aculo.us are stored in the same folder as your script, and then load it into a browser. The display should look like Figure 22.1, and you can use the six buttons at the top of the page to trigger effects.

Adding Effects with a Library continued

![](img/dc3540d1870e97001a88e6a215b15714_467_0.png)

FIGURE 22.1 The library effects example.

## Summary

In this chapter, you learned about some of the many third-party libraries available for JavaScript. These can offer many advantages including easy cross-browser scripting, selection and editing of HTML and CSS values, animation, and more sophisticated user-interface tools such as drag-and-drop.

## Q&A

**Q.** How do I include a third-party JavaScript library into my pages?

**A.** The process varies slightly from library to library. Usually it's simply a matter of including one or more external .js files into the `<head>` part of your web page. See the documentation supplied with your chosen library for specific details.

**Q.** Can I use more than one third-party library in the same script?

**A.** Yes, in theory. If the libraries are well written and designed not to interfere with each other, there should be no problem combining them. In practice, this will depend on the libraries you need and how they were written.

**Q.** Can I build my own library to simplify scripting?

**A.** Yes, as you deal with more complicated scripts, you'll find yourself using the same functions over and over. You can combine them into a library for your own use. This is as simple as creating a .js file.

## Workshop

The workshop contains quiz questions and exercises to help you solidify your understanding of the material covered. Try to answer all questions before looking at the “Answers” section that follows.

## Quiz

- 1. Which of the following objects is *not* a JavaScript library?
  - a. MooTools
  - b. Prototype
  - c. AJAX

- 2. How can you extend jQuery yourself?
  - a. jQuery can't be extended.
  - b. By writing server-side scripts.
  - c. By writing a plug-in or using a prewritten one.

- 3. What other JavaScript third-party library does Script.aculo.us employ?
  - a. Prototype
  - b. Dojo
  - c. jQuery

## Answers

- 1. c. AJAX is a programming technique enabling your scripts to use resources hosted on your server. There are many libraries to help you employ AJAX functionality, but AJAX itself is not a library.
- 2. c. jQuery has a well documented way to write and use plug-ins.
- 3. a. Script.aculo.us uses the prototype.js library.

## Exercises

- Write a simple script using the jQuery library or use an example script from the jQuery website. Run the script using both locally and remotely hosted versions of jQuery. Can you see any difference in performance?
- Visit the Script.aculo.us page at http://script.aculo.us/ to find the complete list of effects. Modify Listing 22.1 to add buttons for one or more additional effects.

This page intentionally left blank

## CHAPTER 23
## Greasemonkey: Enhancing the Web with JavaScript

One of the recent trends is that JavaScript is being used in new ways, both inside and outside web browsers. In this chapter, you'll look at Greasemonkey, a Firefox extension that enables you to write scripts to modify the appearance and behavior of sites you visit. User scripts can also work in Internet Explorer, Opera, and Safari with the right add-ons, and Chrome has native support for user scripts.

### Introducing Greasemonkey

So far in this book, you've been using JavaScript to work on your own sites. In this chapter, you'll take a break from that and learn about a way to use JavaScript on other people's sites. Greasemonkey is an extension for the Firefox browser that enables user scripts. These are scripts that run as soon as you load a page and can make changes to the page's DOM.

A user script can be designed to work on all web pages or to only affect particular sites. Here are some of the things user scripts can do:

- Change the appearance of one or more sites—colors, font size, and so on
- Change the behavior of one or more sites with JavaScript
- Fix a bug in a site before the site author does
- Add a feature to your browser, such as text macros—see the Try It Yourself section later in this chapter for an example

### WHAT YOU'LL LEARN IN THIS CHAPTER:

- How Greasemonkey and user scripts can enhance your web browser
- How to install and configure Greasemonkey in Firefox
- Installing and managing user scripts
- Creating your own user scripts
- Defining metadata for scripts
- Using the Greasemonkey API
- Adding macros to web forms

As a simple example, a user script called Linkify is provided with Greasemonkey. It affects all pages you visit and turns unlinked URLs into hyperlinks. In other words, the script looks for any string that resembles a URL in the page, and if it finds a URL that is not enclosed in an <a> tag, it modifies the DOM to add a link to the URL.

NOTE Greasemonkey was created in 2004 by Aaron Boodman. Its official site is http://www.greasespot.net/. At this writing, the current version of Greasemonkey is 0.9.10.

Greasemonkey scripts can range from simple ones such as Linkify to complex scripts that add a feature to the browser, rearrange a site to make it more usable, or eliminate annoying features of sites such as pop-up ads.

Keep in mind that Greasemonkey doesn't do anything to the websites you visit—it strictly affects your personal experience with the sites. In this way, it's similar to other browser customizations, such as personal style sheets and browser font settings.

## Installing Greasemonkey in Firefox

Greasemonkey works in Firefox for Windows, Macintosh, and Linux platforms. You can install it by visiting the http://www.greasespot.net/ and following the Download link. Use the Add To Firefox button to install Greasemonkey (see Figure 23.1). After installation, you might be asked to restart Firefox before Greasemonkey can be used.

FIGURE 23.1 Use the Add To Firefox button to install Greasemonkey.

![](img/dc3540d1870e97001a88e6a215b15714_472_0.png)

NOTE When you first install Greasemonkey, the extension doesn't do anything—you'll need to install one or more user scripts, as described later in this chapter with “Working with User Scripts,” to make it useful.

### Trixie for Internet Explorer

The Greasemonkey extension was written as a Firefox extension and does not work on other browsers (although user scripts do with the right helpers). Fortunately, there's an alternative for those that prefer Internet Explorer: Trixie is an add-on for Internet Explorer that supports user scripts. Trixie is available free from its official site at http://www.bhelpuri.net/Trixie/. To install Trixie, you will need to make sure that you have the .NET Framework installed.

Trixie supports most of Greasemonkey's features, and user scripts for Greasemonkey often work with Trixie without modification; however, due to differences between Firefox and Internet Explorer, not all Greasemonkey scripts can be run within IE. See the Trixie site for more detailed information on installing and running Trixie.

### Other Browsers

User script features have also appeared for other browsers. Along with Trixie for IE, some other browsers can support user scripts:

- Opera, the cross-platform browser from Opera Software ASA, has built-in support for user scripts and supports Greasemonkey scripts in many cases. See Opera's site for details at http://www.opera.com/.

- From version 4.0, Google's Chrome browser has included native support for Greasemonkey scripts. Behind the scenes, these are converted into Chrome extensions.

- Creammonkey is a beta add-on for Apple's Safari browser to support user scripts. You can find it at http://8-p.info/CreamMonkey/index.html.en.

### User Script Security

Before you get into user scripting, a word of warning: Don't install a script unless you understand what it's doing or you've obtained it from a trustworthy source. Although the Greasemonkey developers have spent a great deal of time eliminating security holes, it's still possible for a malicious script to cause you trouble—at the very least, it could send information about which sites you visit to a third-party website.
