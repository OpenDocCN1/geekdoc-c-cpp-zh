For example, let's say you were sent an email from your favorite hobby website. Unfortunately, that site has an XSS vulnerability, and the email's link also contains scripts that visit all the popular banking websites and sends your session information to the attacker. In the case that you logged into your banking site in the past fifteen minutes prior to clicking the phony email link, you could risk someone having full access to your accounts!

XSS attacks are also a problem when users are allowed to publish information that other users can see. With these kinds of attacks, no phony emails are required. Users simply visiting a page will be vulnerable to injected scripts. For example, let's say an attacker posts a similar script that visits your banking sites to a message board. Another user is looking through message posts and comes across the message with the hidden malicious script. All of a sudden you're in the same boat as with the email attack, because your browser will execute the script as soon as you read the message post.

The best way to prevent against XSS attacks is to encode all the information you display to the user. In MVC, we can use the HTML helper method Encode(), which cancels out any scripting an attacker would have submitted.

```
Download security/front/handling/AndLogging/Encode.html.aspx
<%= Html.Encode("<SCRIPT>alert(\"attacked!\")</SCRIPT>") %>
```

Here we're using the Encode() to render harmless a potential XSS attack. The method converts special characters such as quotes and angle brackets to HTML-safe representations. If you were to load the page from the following code and view the source code, it would look quotes and angle brackets to HTML-safe representations. If you were to load the page from the following code and view the source code, it would look like this:

```
&lt;SCRIPT&gt;alert(&quot;attacked!&quot;)&lt;/SCRIPT&gt;;
```

Although this might not be pretty, it's effectively harmless to the user's browser. It's a good practice to encode all information that is being displayed to the user. For more information on the different types of attacks, the public hacker's site4 contains hundreds of attacks you can test against your site to make sure it is safe.

4. http://ha.ckers.org/xss.html