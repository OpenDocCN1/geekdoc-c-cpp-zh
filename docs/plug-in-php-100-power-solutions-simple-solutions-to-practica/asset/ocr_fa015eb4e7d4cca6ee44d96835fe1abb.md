main browsers. I know, it's a pain, but it has to be done. Luckily, there's a trick to make this easier than it might otherwise be.

# Emulating Internet Explorers 6 and 7

To aid developers who have designed websites to work specifically with older versions, the developers of Internet Explorer created a meta tab that you can add to the head of a web page to make IE think it is an earlier version of itself. Here are the two main meta tags you will use:

```
<meta http-equiv="X-UA-Compatible" content="IE=7" />
<meta http-equiv="X-UA-Compatible" content="IE=5" />
```

This is an example of how to incorporate the IE7 tag:

```
<html>
<head>
<meta http-equiv="X-UA-Compatible" content="IE=7" />
<title>My Website</title>
</head>
<body>
... Website Contents ...
```

There is no IE=6 option (presumably because the rendering engines for IE5 and IE6 are so similar), so using the IE=5 option makes Internet Explorer enter what is known as “quirks” mode, in which it behaves like both IE5 and IE6.

Incidentally, if you wish to force Internet Explorer into full standards mode (to be as compatible as possible with other browsers) you can use the option IE=8. Without the meta tag, Internet Explorer will use its proprietary and optional settings, known as “edge” mode, which you can also select with the option IE=edge. Of course, once you have finished testing, you should remove or comment out these meta tags unless you wish to use one for a particular reason.

In addition to using the meta tags, you should always ensure that you have a suitable HTML doctype declaration at the start of each document. The most commonly found doctype is the following, which has been fully tested and works with all of this book’s plug-ins.

```
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN"
"http://www.w3.org/TR/html4/loose.dtd">
```

> **CAUTION:** If you use a different doctype from the one listed, certain plug-ins may behave differently, and you may find you have to slightly modify them. I often use both the preceding “loose” doctype and the IE7 meta tag to get the most compatible results with other major browsers. Remember, if IE behaves strangely when all other browsers appear to work well with your code, the solution could be to change the doctype or and IE5/IE7 meta tags. If you are interested in the subject of browser compatibility and its various nuances, I recommend visiting the Quirks Mode website at quirksmode.org.