+   - Real-time form data validation: Form data such as user IDs, serial numbers, postal codes, or even special coupon codes that require server-side validation can be validated in a form before the user submits a form.
+   - Auto-completion: A specific portion of form data such as a search term, email address, name, or city name may be auto-completed as the user types.
+   - Load on demand: Based on a client event, a web page can fetch more data in the background, allowing the browser to load pages more quickly.
+   - Sophisticated user interface controls and effects: Controls such as trees, menus, data tables, rich text editors, calendars, and progress bars allow for better user interaction with web pages, generally without requiring the user to reload the page.
+   - Refreshing data and server push: Web pages can repeatedly request or poll a server for up-to-date data to retrieve sports scores, stock quotes, weather, application-specific data, etc. Ajax techniques can be used to get a set of data without reloading a full page. Polling is not the most efficient means of ensuring that data on a page is the most current, but it is normally the best option for web pages at the moment due to the nature of HTTP.
+   - Partial submit: A web page can submit form data without requiring a full page refresh.
+   - Mashups: A web page can obtain data using a server-side proxy or by including an external script to mix external data with your application's or your service's data. You can mix content or data from a third-party application such as Google Maps with your own page.
+   - Web applications: Ajax techniques can be made to create single-page marshaled applications that look and feel much like a desktop application.

# 12.1.1 History and Compatibility

The term "Ajax" was coined by Jesse James Garrett in February 2005, but the technologies that make it possible have been around for many years. Microsoft invented the object that would become today's XMLHttpRequest. The object, which was then called Microsoft.XMLHTTP, served as a way to fetch data from a web server dynamically. It was created as part of an effort to build a more interactive web version of Microsoft Outlook. Once web developers discovered the existence of this object, they began experimenting with using it for their own dynamic web sites.

Over time, a standardized version of this object was proposed to the W3C, called XMLHttpRequest. This has become a web standard that is part of every modern browser, including Firefox, Safari, Opera, and others. Ironically, one browser not to support XMLHttpRequest is Microsoft Internet Explorer 6 and prior, which still use their old Microsoft.XMLHTTP object. In Internet Explorer 7, Microsoft added XMLHttpRequest support to match the other browsers.

The fact that IE did not support XMLHttpRequest object until IE7 has made it more cumbersome to write Ajax applications. Developers who want compatibility with older versions of IE and with compliant browsers must insert checks in their code to see which object to use. Thankfully, there is not much code needed to work around this, because once the object is created, it behaves the same way whether it's a Microsoft.XMLHTTP object or the standard XMLHttpRequest object.

# Self-Check

+   1. What does the term "Ajax" stand for? Is Ajax a programming language? What language(s) and technologies are involved in Ajax?
+   2. Name three situations in which it would be useful to use Ajax on a web site.
+   3. What is the difference between synchronous and asynchronous communication between a web browser and web server? Which style does Ajax use, and why is this helpful?
+   4. Who created the technologies necessary to do Ajax? Which browsers support Ajax today?