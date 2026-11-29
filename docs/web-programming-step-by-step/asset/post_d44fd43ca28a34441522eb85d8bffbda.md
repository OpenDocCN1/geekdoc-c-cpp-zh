
And yet, many sites do seem to retain exactly this sort of stateful interaction with the client. Commercial sites like Amazon.com allow the user to log in and remember a large amount of information about the user's past visits and purchases and are able to display this information to the user (as depicted in Figure 14.1). Social web sites like Facebook or Twitter seem to simply “remember” a lot of information about the person visiting the site. Many of these sites even manage to retain your login information for long periods of time; you can entirely close your browser, shut down your computer, and come back to the site again days later, and the site still remembers you and knows who you are.

You might imagine that the site remembers you by looking at your IP address when you contact it, but this is generally not what is done. IP addresses change frequently, and sometimes multiple users share the same IP address. So an IP address alone does not uniquely identify a client connecting to a web server.

This sort of stateful interaction between a server and a client is based on a mechanism called cookies. Cookies allow higher-level interactions and the ability to simulate long-term sessions between clients and servers. Cookies, originally called “magic cookies,” were created by developers trying to implement an online shopping cart for the Netscape Navigator browser in 1994.

In this section we’ll dive into cookies in detail, discuss what they are and how they’re used, and show code examples for manipulating cookies on the client and server side.

## 14.1.1 What is a Cookie?

A cookie is a small amount of information sent by a server to a browser, and then sent back by the browser on future page requests. Think of it as a small text file that stores temporary scratch notes that the server wants the client to keep track of.

> cookie
> A small amount of text data exchanged between a server and client over many requests.

The normal interaction between a client and server is that the client makes an HTTP request for a particular document, and then the server sends back a response containing that document. When cookies are involved, the interaction is slightly different. The client requests a page, and the server sends back two things: the page that was requested, and a cookie. The server’s expectation is that the client’s browser will store the cookie, and that any time the same client requests another page from the same server, the client will send the same cookie back to the server along with the request. This interaction pattern is shown in Figure 14.2.

![](img/b9238616310716971170a44e5b96fc70_558_0.png)

Figure 14.2 Cookie exchange with web server

The server uses cookies like a short-term memory, a place to store a bit of information about a given client that may connect to it several times. Anything what the server chooses to store in the cookie is up to the author of the site. You can store anything from a client's account name, to various ID numbers about the client, to a history of pages viewed or links clicked, to the state of various UI elements on the page, such as what boxes are checked or what text has been typed into a text box.

The information stored in a cookie depends on what kind of interaction the server wants to provide. Some of the most common uses of cookies are for authentication and user logins, for user tracking, for site personalization, and for maintaining user preferences, settings, and shopping carts. Specifically, a cookie is a name/value pair stored as text strings. The server can set a cookie by specifying the name to give the cookie and the value to store in the cookie. For example, the server can set a username cookie to store the value jsmith, and on future sessions, this name/value pair will be sent back to the server, allowing the server to remember that this user logged in as jsmith. (That's not exactly how user logins are implemented, but we'll talk about that later in this chapter.)

Cookies are a fragile mechanism that cannot be relied upon for long-term important data. When a server sends a cookie to a browser, it has no guarantee that the browser will save the cookie, nor that the browser will not try to modify the cookie. All the server can do is send the cookie to the client and hope that the client sends it back later. For these reasons, cookies are not to be relied upon for storing private data or data that must be kept unmodified long-term. Cookies are stored as plain text on the client's computer, so nothing sensitive like a password should ever be stored in a cookie.

## 14.1.2 Myths About Cookies

Cookies have developed a bit of a bad reputation in some circles. Some sites and users warn that cookies are dangerous or a threat to your security on the web. Various anti-virus or anti-malware programs try to flag cookies as dangerous items that must be deleted.

Here are some of the more commonly repeated incorrect myths about cookies:

- Myth: Cookies are like worms/viruses and can erase data from the user's hard disk.
- Myth: Cookies are a form of spyware and can steal your personal information.
- Myth: Cookies generate pop-ups and spam.
- Myth: Cookies are only used for advertising.

None of the above statements are true, but they are nonetheless often repeated. Cookies are simple, innocuous chunks of text content that do not have the power to perform any of the nefarious actions listed above. Below are the true facts about cookies and their role in a browser:

- Fact: Cookies are only data, not program code.
- Fact: Cookies cannot erase or read information from the user's computer.
- Fact: Cookies are usually anonymous (do not contain personal information).
- Fact: Cookies can be used by the owner of a particular site to track your viewing habits on that site. (This is called a "tracking cookie.")
- Fact: Cookies are associated with a particular domain name and are sent only on requests to that specific site, so a cookie for one site will never be sent to a different site.

Cookies are unable to execute code or introduce malware or viruses into your computer. It is an overreaction to entirely disable cookies in one's web browser, or to run software to clean up and delete cookies frequently from your machine. Much of the web nowadays actually won't work properly if you have cookies disabled; many sites issue a warning and reject you if you won't take their cookies.

The only possible area of concern with cookies is that a cookie can help a site to observe your browsing history on that site. A cookie used for this purpose is sometimes called a tracking cookie. A tracking cookie isn't able to watch every site you visit on the web and report this information back to a malicious site owner, it's only able to remember what pages you have visited within one particular site and send the information back to the owner of that site.

The one case where tracking cookies can compromise privacy is when they are used by advertisers. When two different sites link to an image from the same advertiser, the advertiser is able to see via cookies that the same user (you) has visited both of those sites. Figure 14.3 depicts this process. This allows large web advertising companies to gain a bit of information about users' browsing habits. If you don't like advertisers knowing about your surfing habits, you can disable "third-party cookies" in your browser settings.

**tracking cookie**
A cookie used primarily to monitor the browsing history and habits of the client.

![](img/b9238616310716971170a44e5b96fc70_560_0.png)

Figure 14.3 Advertisement with a tracking cookie

## 14.1.3 Lifecycle of a Cookie

When a server sends a cookie to a client's browser, it also specifies an expiration date indicating how long it would like the browser to remember that cookie. The server would like the browser to throw out or delete the cookie once that expiration date has passed, and no longer send it with future requests. This leads to two major patterns of cookie usage and lifetimes.

**session cookie**
A cookie used for a short period of time to remember information about interactions the user has had with the site.

The most commonly used kind of cookie is called a session cookie. A session cookie is a cookie that is being used to store information about the user's current active interactions with the server over a short period of time. For example, if the user connects and surfs the site for half an hour, the session cookies might remember state across all of those page views for that half hour. If the user then left the site and returned a few hours or days later, the session cookies would be expired and no longer apply to pages viewed later.

When the browser receives a session cookie, it knows that this cookie has a very short duration and will expire soon. So the browser often just stores session cookies temporarily in the computer's RAM memory. When the browser shuts down, it throws away any session cookies remaining. For these reasons, session cookies are not used to store or track any important long-term information.

Another common type of cookie is called a persistent cookie. A persistent cookie is one with an expiration date far in the future, anything from days to years. Persistent cookies are saved on the user's hard disk and persist after the browser shuts down and restarts later. A persistent cookie stores long-term information that the server wants to associate with that user. Persistent cookies are how sites like Amazon and Facebook remember you even if you go back to the site the next day or week.

**persistent cookie**
A cookie stored long-term on the client's computer to remember important data across many visits over a long period.

The site author can set the expiration of a persistent cookie as far in the future as desired, even years or decades from the current date. Some sites like Gmail or Facebook remember your user login information in persistent cookies, and this way you don't need to re-log-in every time you visit the same site again. But the problem is that if your computer
