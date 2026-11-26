be used. You can provide some additional information in the link so that the subject and body of the message also have default values. You do this by adding subject and body variables to the mailto link. You separate the variables from the email address with a question mark (?), the value from the variable with an equal sign (=), and then separate each of the variable and value pairs with an ampersand (&). You don't have to understand the variable/value terminology at this point. Here is an example of specifying a subject and body for the preceding email address example:

```
`<a href="mailto:author@somedomain.com?subject=Book Question&body= When is the next edition coming out?">author@somedomain.com</a>`
```

When a user clicks this link, an email message is created with author@somedomain.com as the recipient, Book Question as the subject of the message, and When is the next edition coming out? as the message body.

Before you run out and start plastering your email address all over your web pages, I have to give you a little warning and then let you in on a handy trick. You're no doubt familiar with spammers that build up databases of email addresses and then bombard them with junk mail advertisements. One way spammers harvest email addresses is by using programs that automatically search web pages for mailto links.

Fortunately, there is a little trick that will thwart the vast majority of spammers. This trick involves using character entities to encode your email address, which confuses scraping programs that attempt to harvest your email address from your web pages. As an example, take the email address, jcmeloni@gmail.com. If you replace the letters in the address with their character entity equivalents, most email harvesting programs will be thrown off. Louscac ASCII character entities begin at #97; for example, letter j is #106; c is &#99;, and so on. Replacing all the characters with their ASCII attributes produces the following:

```
`<a href="mailto:&#106;&#097;&#099;&#107;&#064;&#115;&#111;&#109;&#101;&#100;&#111;&#109;&#097;&#105;&#110;&#099;&#046;&#099;&#111;&#109;">&#106;&#097;&#099;&#107;&#064;&#115;&#111;&#109;&#101;&#100;&#111;&#109;&#097;&#105;&#110;&#099;&#046;&#099;&#111;&#109;</a>`
```

Because the browser interprets the character encoding as, well, characters, the end result is the same from the browser's perspective. However, automated email harvesting programs search the raw HTML code for pages, which in this case is showing a fairly jumbled-looking email address. If you don't want to figure out the character encoding for your own address, just type email address encoder in your search engine and you will find some services online that will produce an encoded string for you.

> **TIP**
> 
> If you want to specify only an email message subject and not the body, you can just leave off the ampersand and the body variable, equal sign, and value text string as follows:
> 
> `<a href="mailto: author@somedomain.com? subject= Book Question> author@somedomain.com</a>`

> **TIP**
> 
> It is customary to put an email link to the web page author at the bottom of every web page. Not only does this make it easy for others to contact you, it gives them a way to tell you about any problems with the page that your testing might have missed. Just don't forget to use the email address character entity trick so that your address flies under the radar of spammers.