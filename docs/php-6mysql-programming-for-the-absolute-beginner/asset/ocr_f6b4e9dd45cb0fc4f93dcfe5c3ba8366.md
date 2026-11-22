# # SENDING DATA WITHOUT A FORM

It can be very handy to send data to a server-side program without using a form. This little-known trick can really enhance your web pages without requiring a lick of PHP programming. The Link Demo page (linkDemo.html) shown in Figures 2.9 and 2.10 illustrate this phenomenon.

# ## Understanding the get Method

All the links in the linkDemo.html page use a similar trick. As you recall from earlier in the chapter, form data can be sent to a program through two different methods. The post method is the technique usually in your forms, but you’ve been using the get method all along, because normal HTML requests actually are get requests. The get mechanism encodes all the data from the form into the URL before sending the request to the server. The server-side program can then pull all the information it needs from the URL. The interesting thing is that you can send form data to any program that knows how to read get requests by embedding the request in your URL. You don’t really need a form!

![](bbox=[0.13, 0.45, 0.73, 0.79])

**FIGURE 2.9** The links on this page appear ordinary, but they are unusually powerful.