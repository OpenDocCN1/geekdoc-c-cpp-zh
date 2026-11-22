If you usually write all your web pages with a plain text editor, you should be fine. If you tend to rely on higher-end tools like Microsoft FrontPage or Macromedia Dreamweaver, you should put those tools aside for a while and make sure you can write solid HTML by hand. You should know how to build standard web pages using modern standards (XHTML 1.0 strict is preferred), including form elements and cascading style sheets (CSS). If you need a refresher, please see the examples on my website: http://www.aharrisbooks.net.

Earlier editions of this text used HTML 4.0, but for this edition, I've switched entirely to XHTML 1.0 strict. This standard is a big improvement for a number of reasons:

+   - If you use a validator like the one at validator.w3.org, you'll know instantly if your page has any XHTML errors that could cause you big problems later on.
+   - XHTML disallows any formatting tags (like <font> and <center>). All formatting is done in the CSS code.
+   - The XHTML that your program creates will be cleaner, because it won't have formatting tags.
+   - Tables are no longer used for layout, so your PHP programs will be a lot easier to write.

# ## PROGRAMMING ON THE WEB SERVER

The Internet is all about various computers communicating with each other. The prevailing model of the Internet is the notion of clients and servers. You can understand this better by imagining a drive-through restaurant. As you drive to the little speaker, a barely intelligible voice asks for your order. You ask for your cholesterolburger supreme and the teenager packages your food. You drive up, exchange money for the meal, and drive away. Meanwhile, the teenager waits for another customer to appear.

The Internet works much like this model. Large permanent computers called web servers host web pages and other information. They are much like the drive-through restaurant. Users drive up to the web server using a web browser. The data is exchanged and the user can read the information on the web browser.

What's interesting about this model is the interaction doesn't have to stop there. Since the client (user's) machine is a computer, it can be given instructions. Commonly, the JavaScript language stores special instructions in a web page. These instructions (like the HTML code itself) don't mean anything on the server. Once the page gets to the client machine, the browser interprets the HTML code and any other JavaScript instructions.

While much of the work is passed to the client, there are some disadvantages to this client-side approach. Programs designed to work inside a web browser are usually greatly restricted in the kinds of things they can do. A client-side web program usually cannot access the user's