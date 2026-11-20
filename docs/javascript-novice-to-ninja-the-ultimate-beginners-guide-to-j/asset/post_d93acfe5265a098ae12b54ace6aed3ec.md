
view.response.addEventListener('click', (event) =>
  game.check(event, false);
});

First of all we create a variable called url to store a reference to the URL. Then we use the Fetch API, which returns a promise. If this is successful, then we use the json() method, which returns the data as a JavaScript object. If this is successful, then we register the two event handlers that were initially at the end of the file (these need removing from the end of the file). This means the start button won’t work until the data has finished loading.

Everything else in the file stays the same. Keeping the quiz data in a separate file and loading it using Ajax is beneficial as it keeps the question data separate from the actual application logic. It means it’s much easier to edit all in one place. It also means we could potentially create lots of different JSON quiz files that could be linked to, enabling a variety of different quizzes to be played.

![](img/e25e4472c1fc278a7ec6b680e8bc627d_554_0.png)

### 13-4. Ajaxed Quiz Ninja

You can see a live example on CodePen^11.

## Chapter Summary

- Ajax is a technique for sending and receiving data asynchronously in the background.
- The data can be sent in many forms, but it is usually in JSON.
- Ajax can be used for making partial page updates without having to do a full page reload.

11. https://codepen.io/daz4126/pen/LdKby

- Ajax can be used for communicating with external APIs.
- Ajax requests can be made using the Fetch API.
- The Response interface allows you to control the response received from a request or to create your own response objects.
- The Request interface allows you to create a request object that contains information about the request being made, such as the URL and headers.
- The Headers interface allows you to create HTTP headers that can be added to a request or response object.
- Requests can retrieve data using a GET request, or send data using a POST request.
- The FormData interface makes it easier to send data from forms.

In the next chapter, we’ll look at some APIs that comprise part of the HTML5 specification, then learn how to implement them.

## Chapter 14

## HTML5 APIs

HTML5 is the latest version of the Hypertext Markup Language used to create web pages. The latest iteration is HTML 5.1, which finally became a W3C recommendation in November 2016.

HTML5 was for HTML what ES6 was for JavaScript – it added a large number of new features to the specification. It also went beyond the actual markup language and brought together a number of related technologies such as CSS and JavaScript. We’ve already seen in Chapter 8 some of the new form elements as well as the validation API that has been introduced. In this chapter, we’ll be looking at some of the other APIs that were made available in HTML5 and beyond.

In this chapter, we’ll cover the following topics:

- The development of HTML5 and the JavaScript APIs
- The data- attribute
- HTML5 APIs—local storage, geolocation, web workers, and multimedia
- Drawing shapes with canvas
- Shims and polyfills — how to make the most of HTML5 APIs, even when they're without browser support

## HTML5

The W3C plans to develop future versions of HTML5 much more frequently than previously, using smaller version increments. HTML 5.1 has already become the latest standard, and HTML 5.2 is in development. You can read more about the new features in HTML5.1 and what to expect in HTML 5.2 on SitePoint¹.

The HTML5 specification is separated into modules that allow different features to be developed at different paces then implemented without having to wait for other features to be completed. It also means that when a previously unforeseen development occurs, a new module can be created to cater for it. Modules can be at different stages of maturity, from ideas to full implementation. A useful site that checks to see if a specific feature can be used is Can I Use².

You can find out more about the HTML5 standard by reading Jump Start HTML5 by Tiffany Brown, Kerry Butters, and Sandeep Panda³.

1. https://www.sitepoint.com/whats-new-in-html-5-1/
2. http://caniuse.com/
3. https://www.sitepoint.com/premium/books/jump-start-html5

## The data- Attribute

The data- attribute is a way of embedding data in a web page using custom attributes that are ignored by the browser. They're also private to a page, so are not intended to be used by an external service – their sole purpose is to be used by a JavaScript program. This means they're perfect for adding data that can be used as a hook that the program utilizes to access information about a particular element on the page.

The names of these attributes can be decided by the developer, but they must use the following format:

- Start with `data-`.
- Contain only lowercase letters, numbers, hyphens, dots, colons or underscores.
- Include an optional string value.

Examples could be:

```
data-powers = 'flight superSpeed'
data-rating = '5'
data-dropdown
data-user = 'DAZ'
data-max-length = '32'
```

The information contained in the attributes can be used to identify particular elements. For example, all the elements with an attribute of `data-dropdown` could be identified as dropdown menu. The values of the attributes can also be used to filter different elements. For example, we could find all the elements that have a `data-rating` value of 3 or more.

Each element has a dataset property that can be used to access any `data-` attributes it contains. Here's an example of some markup:

```
<div id="hero" data-powers='flight superSpeed'>
Superman
</div>
```

The `data-powers` attribute can be accessed using the following code:

```
const superman = document.getElementById('hero');
const powers = superman.dataset.powers;
// 'flight superSpeed'
```

Notice that the data- prefix is dropped. To access the attribute, powers is used as if it's a property of the dataset object. If a data- attribute's name contains hyphens, they are replaced with camel-case notation, so data-max-length would be accessed using dataset.maxLength.

## Browser Support

The support for the data- attribute is generally very good in modern browsers. Even Internet Explorer 8 has partial support! Some older browsers are unable to understand the dataset property, however, but any data- attribute can be found using the standard getAttribute method. So the previous code could be replaced with the following if you still need to support older browsers:

```
const powers = superman.getAttribute('data-powers');
```

The restriction of only using a string value can be overcome by encoding any JavaScript object or value as a JSON string, then performing type-conversion later, as required. For example, the value of data-max-length will return a string, but can easily be converted into a number using the following code:

```
const maxLength = Number(element.dataset.maxLength);
```

Data attributes provide a convenient way of adding data directly into the HTML markup, enabling a richer user experience.

## HTML5 APIs

The HTML5 specification contains a number of APIs that help to gain access to hardware, such as cameras, batteries, geolocation, and the graphics card.

Hardware evolves quickly, and APIs are frequently introduced to give developers access, and control new features that appear in the latest devices.

In this section, we’ll look at some of the more popular APIs that are already supported in most modern browsers. However, due to the ever-changing nature of most APIs, it’s still best practice to use feature detection before using any of the API methods.

## HTML5 Web Storage

The Web Storage API provides a key-value store on the client’s computer that is similar to using cookies but has fewer restrictions, more storage capacity, and is generally easier to use. This makes it perfect for storing information about users, as well as storing application-specific information that can then be used during future sessions.

The Web Storage API has some crucial differences with cookies:

- Information stored is *not* shared with the server on every request.
- Information is available in multiple windows of the browser (but only if the domain is the same).
- Storage capacity limit is much larger than the 4KB limit for cookies⁴.
- Any data stored does not automatically expire as it does with cookies. This potentially makes cookies a better choice for something like showing a popup once a day.

If a browser supports the Web Storage API, the window object will have a property called localStorage, which is a native object with a number of properties and methods used to store data. The information is saved in the form of key-value pairs, and the values can only be strings. There is also a sessionStorage object that works in the same way, although the data is only saved for the current session.
