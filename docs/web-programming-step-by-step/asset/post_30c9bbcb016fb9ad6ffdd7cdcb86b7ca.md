
properties named time, sender, and body, all of which are strings. The syntax of this data is essentially the same as the syntax for declaring JavaScript objects. JSON's name comes from the fact that it uses JavaScript's object literal notation to store data.

```
{
 "messages": [
 {
 "time": "1:57",
 "sender": "Jessica Miller",
 "body": "So do we have a title for the book yet?"
 },
 {
 "time": "1:58",
 "sender": "Marty Stepp",
 "body": "i was hoping we'd use one that is a pun on my name?"
 },
 {
 "time": "2:03",
 "sender": "Jessica Miller",
 "body": "sheesh"
 }
 ]
}
```

## Example 12.34 Chat log data in JSON

JSON's data format is not exactly identical to JavaScript's notation for objects. For example, all object property names in JSON must be enclosed in quotes. Also, JSON objects may not have functions as properties, and some characters are forbidden in JSON data for compatibility reasons. But for the most part, you can think of the syntaxes as being the same. (For example, whitespace in JSON data is generally insignificant except for inside strings.)

The thing that makes JSON an ingenious format for storing Ajax data is that JavaScript can easily take this kind of text and execute it as JavaScript code, which will create and return the object represented by the JSON data. Then you can access all of the properties and data in the object directly without needing to walk any DOM. Brilliant! In the next section we'll demonstrate a full example.

## 12.4.3 Processing JSON Data

Retrieving JSON data is not any different than retrieving XML data; you can use the same Ajax objects as covered previously in this chapter. Recall that Prototype can help us retrieve data with Ajax.Request, as shown in Example 12.35. This part is identical to how you'd fetch XML data.

```
function handleJsonData() {
 new Ajax.Request("chatlog.php?date=20120219",
 {
 method: "GET",
 onSuccess: ajaxSuccess,
 onFailure: ajaxFailed,
 onException: ajaxFailed
 });
}
```

## Example 12.35 Fetching JSON data using Ajax.Request

The key difference with JSON is in what you do with the data after you fetch it. If this were XML, we'd parse the data from ajax.responseXML piece using the XML DOM to traverse the hierarchy of tags, calling functions like getElementsByTagName or getAttribute. In JSON the data is stored in ajax.responseText, and we can simply call a global browser function named JSON.parse to fully parse the data and return it as a JavaScript object. (Some browsers also put JSON data in an object named ajax.responseJSON, but support for this is spotty, so we'll avoid it.) Example 12.36 demonstrates parsing and using JSON data returned from an Ajax request. The data being examined here is assumed to be the chat log data shown in the previous Example 12.34. As you can see, JSON allows you to use the data just as though it were an object you had declared in your code. The overall object returned from JSON.parse has a single property named messages, which is an array storing three elements. Each of those three array elements is a nested object with three properties named time, sender, and body, all of which are strings. Your code can access these properties to utilize the data that was sent back from the server.

```
function ajaxSuccess(ajax) {
 var data = JSON.parse(ajax.responseText);
 alert(data.messages[0].time); // 1:57
 alert(data.messages[2].sender); // Jessica Miller
 alert(data.messages.length); // 3
 for (var i = 0; i < data.messages.length; i++) {
 alert("Message from " + data.messages[i].sender + " at "
 data.messages[i].time + ": " + data.messages[i].body);
 }
}
```

## Example 12.36 Parsing and using JSON data

If you want to perform the opposite conversion, to convert an object into a string that could be sent as JSON data, there is a JSON.stringify function available. We won't use that function in our examples, but it can be useful if your page wants to post data back to a server in JSON format.

Table 12.7 summarizes the two global functions for interacting with JSON data in JavaScript.

| Function Name | Description |
| :--- | :--- |
| JSON.parse(text) | converts the given string of JSON data into an equivalent JavaScript object and returns that object |
| JSON.stringify(object) | converts a JavaScript object into a string of JSON data; the complement of JSON.parse |

## Table 12.7 Global JSON functions

Prior to the existence of the convenient JSON functions, it was common to parse JSON data by calling a global JavaScript function named eval, which accepts a string of text as its parameter and executes that string as if it were JavaScript code. That is essentially the same thing that JSON.parse does, except that eval is less secure. Any code whatsoever that is embedded in a string would be executed by eval, including malicious code that tries to damage the web page or compromise sensitive data. By contrast, JSON.parse carefully checks the string passed to it to make sure it does not contain any malicious content. The use of eval (for JSON or otherwise) is highly discouraged. We won't show a code example for the use of eval, because we don't want to encourage its use. Some older browsers don't support JSON.parse, but all relatively modern ones (including Internet Explorer, or of version 8.0) do support it. For older legacy browsers, there are libraries that can be used to augment the browser and add these functions to it. See the References section.

## Example Program: Books

Suppose we have a PHP web service on the server called books_json.php that outputs information about books in JSON format. This service is identical to the books.php service discussed in the XML section (you may want to skip back to that example for reference as you read this section), except that its data is returned as JSON data. For example, consider the following request:

http://webster.cs.washington.edu/books_json.php?category=cooking

The preceding request would return the JSON data shown in Example 12.37. The data represents a JavaScript with a single property named books, which is an array of nested objects. In the case of this particular query (for the "cooking" category), the books array contains three elements. Each element is an object containing properties named category, year, price, title, and author.

```
{
    "books": [
        {"category": "cooking", "year": 2009, "price": 22.00,
        "title": "Breakfast for Dinner", "author": "Amanda Camp"},
        {"category": "cooking", "year": 2010, "price": 75.00,
        "title": "21 Burgers for the 21st Century", "author": "Stuart Reges"},
        {"category": "cooking", "year": 2005, "price": 30.00,
        "title": "The Four Food Groups of Chocolate", "author": "Victoria Kirst"}
    ]
}
```

## Example 12.37 JSON data response for book category query

The code for processing such JSON data upon its return from the server is shown in Example 12.38. We can directly access the books array stored in the data result object, looping over the books and injecting various information about them into the onscreen web page.

```
function showBooks(ajax) {
    // add all books from the JSON data to the page's bulleted list
    var data = JSON.parse(ajax.responseText);
    for (var i = 0; i < data.books.length; i++) {
        var li = document.createElement("li");
        li.innerHTML = data.books[i].title + ", by " +
        data.books[i].author + " (" + data.books[i].year + ")";
        $("books").appendChild(li);
    }
}
```

Books for sale:

- Breakfast for Dinner, by Amanda Camp (2009)
- 21 Burgers for the 21st Century, by Stuart Reges (2010)
- The Four Food Groups of Chocolate, by Victoria Kirst (2005)

## Example 12.38 Processing JSON book data

It is quite striking to compare Example 12.38's code to the equivalent XML processing code in Example 12.30. Though the two pieces of code perform exactly the same function, the new JSON code is much shorter and simpler. For tasks like this one, JSON can be a much more convenient for transferring and processing server-side data.
