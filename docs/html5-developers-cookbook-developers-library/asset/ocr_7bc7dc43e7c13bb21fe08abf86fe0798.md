# BEGINNER RECIPE:
Building an HTML5 Starter Document

You are about to go to HTML5, so let's go to the top of the HTML document. Although the content in this immediate section does not contain new elements, there is a new way to write them, so it is best to be aware before we start getting into the body.

# doctype

Does this look familiar?

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
```

The doctype should be the very first line in an HTML document. Called a Document Type Definition (DTD), the doctype is a web standards requirement, and it tells the browser how to process the document, which is why it must be the first thing in your HTML document. If you didn't use a doctype or you put any other code before the doctype, then the browser would be in quirks mode, and chances are the code you have written would not work properly in some browsers.

It's unlikely that you would want to memorize the previous doctype. Why would you doctype? It's horrible and clunky. In HTML5, you now have a nice, easy-to-remember doctype:

```
<!DOCTYPE html>
```

Honestly, that's all it is. This is all you need to tell the browser you are in standards mode. If a browser does not implement HTML5, the page will still work. If you used <!doctype html>, it wouldn't trigger quirks mode as well. This doctype has been chosen so it will always work in browsers, no matter what the latest version of the language is.

> Note
> If you refer to http://infomesh.net/html/history/early/, you can see the earliest HTML document, from November 13, 1990. The markup is really simple, and its simplicity reminds us of the HTML5 doctype. In fact, if you added the new doctype to that page, it would validate!

# Character Encoding

The first line you need inside the head is the charset declaration, which tells the browser how the file should be interpreted; in this case, you want to send it an HTML document.

In HTML 4, it looks like this:

```
<meta http-equiv="Content-Type" content="text/html; charset=utf-8">
```