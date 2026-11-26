
Each of the `<a href>` links in Listing 7.1 makes an underlined link leading to a corresponding `<a id>` anchor—or it would if I had filled in all the text. Only A and Z will work in this example because only the A and Z links have corresponding text to link to, but feel free to fill in the rest on your own! Clicking the letter Z under Alphabetical Index in Figure 7.1, for example, takes you to the part of the page shown in Figure 7.2.

FIGURE 7.1 The `<a id>` tags in Listing 7.1 don't appear at all on the web page. The `<a href>` tags appear as underlined links.

![](img/dc3540d1870e97001a88e6a215b15714_136_0.png)

FIGURE 7.2 Clicking the letter Z on the page shown in Figure 7.1 takes you to the appropriate section of the same page.

![](img/dc3540d1870e97001a88e6a215b15714_136_1.png)

Having mastered the concept of linking to sections of text within a single page, you can now learn to link together other pieces of web content.

## Linking Between Your Own Web Content

As you learned earlier in this chapter, you do not need to include `http://` before each address specified in the `href` attribute when linking to content within your domain (or on the same computer, if you are viewing your site locally). When you create a link from one file to another file within the same domain or on the same computer, you don't need to specify a complete Internet address. In fact, if the two files are stored in the same folder, you can simply use the name of the HTML file by itself:
`<a href="page2.html">Go to Page 2.</a>`

As an example, Listing 7.2 and Figure 7.3 show a quiz page with a link to the answers page shown in Listing 7.3 and Figure 7.4. The answers page contains a link back to the quiz page. Because the page in Listing 7.2 links to another page in the same directory, the filename can be used in place of a complete address.

### Listing 7.2 The historyanswers.html file

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
"http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>History Quiz</title>
</head>
<body>
<h1>History Quiz</h1>
<p>Complete the following rhymes. (Example: William the Conqueror
Played cruel tricks on the Saxons in...ten sixty-six.)</p>
<ol>
<li>Columbus sailed the ocean blue in...<li>
<li>The Spanish Armada met its fate in...<li>
<li>London burnt like rotten sticks in...<li>
</ol>
<p style="text-align: center;font-weight: bold;">
<a href="historyanswers.html">Check Your Answers</a>
</p>
</body>
</html>
```

FIGURE 7.3 This is the historyquiz.html file listed in Listing 7.2 and referred to by the link in Listing 7.3.

![](img/dc3540d1870e97001a88e6a215b15714_138_0.png)

### Listing 7.3 The historyanswers.html File That historyquiz.html Links To

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
"http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">

<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>History Quiz Answers</title>
</head>

<body>
<h1>History Quiz Answers</h1>
<ol>
<li>...fourteen hundred and ninety-two...</li>
<li>...fifteen hundred and eighty eight...</li>
<li>...sixteen hundred and sixty six...</li>
</ol>
<p style="text-align: center; font-weight: bold;">
<a href="historyquiz.html">Return to the Questions</a></p>
</body>
</html>
```

![](img/dc3540d1870e97001a88e6a215b15714_139_0.png)

FIGURE 7.4 The Check Your Answers! link in Figure 7.3 takes you to this address page. The Return to the Questions link takes you back to what's shown in Figure 7.3.

Using filenames instead of complete Internet addresses saves you a lot of typing. More important, the links between your pages will work properly no matter where the group of pages is stored. You can test the links while the files are still on your computer's hard drive. You can then move them to a web server, a CD-ROM, a DVD, or a memory card, and all the links will still work correctly. There is nothing magic about this simplified approach to identifying web pages—it all has to do with web page addressing, as you've already learned.

## Linking to External Web Content

The only difference between linking to pages within your own site and linking to external web content is that when linking outside your site, you need to include the full address to that bit of content. The full address includes the `http://` before the domain name, and then the full pathname to the file (for example, an HTML file, image file, multimedia file, and so on).

For example, to include a link to Google from within one of your own web pages, you would use this type of absolute addressing in your `<a>` link: `<a href="http://www.google.com/">Go to Google</a>`

You can apply what you learned in previous sections to creating links to named anchors on other pages. Linked anchors are not limited to the same page. You can link to a named anchor on another page by including the address or filename followed by `#` and the anchor name. For example, the following link would take you to an anchor named `photos` within the `african.html` page inside the `elephants` directory on the domain `www.takeme2thezoo.com`.

```
<a href="http://www.takemetothezoo.com/elephants/african.html#photos"> Check out the African Elephant Photos!</a>
```

If you are linking from another page already on the `www.takemetothezoo.com` domain (because you are, in fact, the site maintainer), your link might simply be as follows:

```
<a href="#elephants/african.html#photos">Check out the African Elephant Photos!</a>
```

The `http://` and the domain name would not be necessary in that instance, as you have already learned.

> CAUTION Be sure to include the `#` symbol only in `<a href>` link tags. Don't put the `#` symbol in the `<a id>` tag; links to that name won't work in that case.

## Linking to an Email Address

In addition to linking between pages and between parts of a single page, the `<a>` tag allows you to link to email addresses. This is the simplest way to enable your web page visitors to talk back to you. Of course, you could just provide visitors with your email address and trust them to type it into whatever email programs they use, but that increases the likelihood for errors. By providing a clickable link to your email address, you can make it almost completely effortless for them to send you messages and eliminate the chance for typos.

An HTML link to an email address looks like the following:

```
<a href="mailto:yourusername@yourdomain.com">Send me an email message.</a>
```

The words `Send me an email message` will appear just like any other `<a>` link.

If you want people to see your actual email address (so that they can make note of it or send a message using a different email program), include it both in the `href` attribute and as part of the message between the `<a>` and `</a>` tags, like this:

```
<a href="mailto:you@yourdomain.com">you@yourdomain.com</a>
```

In most web browsers, when someone clicks the link, she gets a window into which she can type a message that is immediately sent to you—whatever email program the person uses to send and receive email will automatically be used. You can provide some additional information in the link so that the subject and body of the message also have default values. You do this by adding `subject` and `body` variables to the `mailto` link. You separate the variables from the email address with a question mark (`?`), the value from the variable with an equal sign (`=`), and then separate each of the variable and value pairs with an ampersand (`&`). You don't have to understand the variable/value terminology at this point. Here is an example of specifying a subject and body for the preceding email address example:

```
<a href="mailto:author@somedomain.com?subject=Book Question&body= When is the next edition coming out?">author@somedomain.com</a>
```

When a user clicks this link, an email message is created with `author@somedomain.com` as the recipient, `Book Question` as the subject of the message, and `When is the next edition coming out?` as the message body.

Before you run out and start plastering your email address all over your web pages, I have to give you a little warning and then let you in on a handy trick. You're no doubt familiar with spammers that build up databases of email addresses and then bombard them with junk mail advertisements. One way spammers harvest email addresses is by using programs that automatically search web pages for `mailto` links.

Fortunately, there is a little trick that will thwart the vast majority of spammers. This trick involves using character entities to encode your email address, which confuses scraping programs that attempt to harvest your email address from your web pages. As an example, take the email address, `jcmeloni@gmail.com`. If you replace the letters in the address with their character entity equivalents, most email harvesting programs will be thrown off. Lowercase ASCII character entities begin at `#97`; for example, letter `j` is `#106`; `c` is `&#99;`, and so on. Replacing all the characters with their ASCII attributes produces the following:

```
<a href="mailto:&#106;&#097;&#099;&#107;&#064;&#115;&#111;&#109;&#101;&#100;&#111;&#109;&#097;&#105;&#110;&#099;&#046;&#099;&#111;&#109;">&#106;&#097;&#099;&#107;&#064;&#115;&#111;&#109;&#101;&#100;&#111;&#109;&#097;&#105;&#110;&#099;&#046;&#099;&#111;&#109;</a>
```

Because the browser interprets the character encoding as, well, characters, the end result is the same from the browser's perspective. However, automated email harvesting programs search the raw HTML code for pages, which in this case is showing a fairly jumbled-looking email address. If you don't want to figure out the character encoding for your own address, just type `email address encoder` in your search engine and you will find some services online that will produce an encoded string for you.

> TIP
>
> If you want to specify only an email message subject and not the body, you can just leave off the ampersand and the `body` variable, equal sign, and value text string as follows:
>
> `<a href="mailto:author@somedomain.com?subject=Book Question">author@somedomain.com</a>`

> TIP
>
> It is customary to put an email link to the web page author at the bottom of every web page. Not only does this make it easy for others to contact you, it gives them a way to tell you about any problems with the page that your testing might have missed. Just don't forget to use the email address character entity trick so that your address flies under the radar of spammers.
