
## NOTE

I've also included the opening brace ({) on the first line of the function. This is a common style, but you can also place the brace on the next line or on a line by itself.

Next, the function needs to calculate the average of the four parameters. You can calculate this by adding them and then dividing by the number of parameters (in this case, 4). Thus, here is the next line of the function:

```
var result = (a + b + c + d) / 4;
```

This statement creates a variable called result and calculates the value assigned to result by adding the four numbers and then dividing by 4. (The parentheses are necessary to tell JavaScript to be absolutely sure to perform the addition before the division.)

To send this result back to the script that called the function, you use the return keyword. Here is the last part of the function:

```
return result;
}
```

## LISTING 8.3 The average Function in an HTML Document

```
<!DOCTYPE html>
<html lang="en">
<head>
<title>Function Example: Average</title>
<script type="text/JavaScript">
function average(a,b,c,d) {
var result = (a + b + c + d) / 4;
return result;
}
</script>
</head>
<body>
<h1>Function Example: Average</h1>
<p>The following is the result of the function call.</p>
<script type="text/JavaScript">
var score = average(3,4,5,6);
document.write("The average is: " + score);
</script>
</body>
</html>
```

If you open the script in Listing 8.3 in your web browser, you will see something like the result displayed in Figure 8.2, which shows the average printed on the screen, courtesy of the document.write method.

![](img/fd1a045802321d7c8ab685a617971216_219_0.png)

FIGURE 8.2 The output of the average function example.

You can use a variable with the function call, as shown in this listing. This statement averages the numbers 3, 4, 5, and 6 and stores the result in a variable called score:

```
var score = average(3, 4, 5, 6);
```

> **TIP**
> 
> You can also use the function call directly in an expression. For example, you could use the alert statement to display the result of the function alert (average(1, 2, 3, 4)).

## Introducing Objects

In the preceding chapter, you learned how to use variables to represent different kinds of data in JavaScript. JavaScript also supports objects, or data structures that can store multiple data items and functions; objects were mentioned briefly in that chapter as well. Whereas a variable can have only one value at a time, an object can contain multiple values, which enables you to group related data items into a single object.

In this chapter, you'll learn how to define and use your own objects. You've already worked with some of them, including the following:

- DOM objects—These objects enable your scripts to interact with elements of the web browser and web documents. You learned about these in Chapter 6, “Understanding Dynamic Websites and HTML5 Applications.”
- Built-in objects—These include strings and arrays, which you learned about in Chapter 7, “JavaScript Fundamentals: Variables, Strings, and Arrays.”

The syntax for working with all three types of objects—DOM objects, built-in objects, and custom objects—is the same, so even if you don’t end up creating your own objects, you should have a good understanding of JavaScript’s object terminology and syntax.

## Creating Objects

When you created an array in the preceding chapter, you used the following JavaScript statement:

```
var scores = new Array(4);
```

The new keyword tells the JavaScript interpreter to use built-in functionality to create an object of the Array type. Objects have one or more properties—essentially, properties are variables, with values, that are stored within the object. For example, in Chapter 6, you learned you can use the location.href property to give you the URL of the current document because the value (the URL) is assigned to that property, just as a value is assigned to a variable. The href property is one of the properties of the location object in the DOM.

You’ve also used the length property of String objects, as in the following example from the preceding chapter:

```
var stringtest = "This is a test.";
document.write(stringtest.length);
```

To reiterate, as with variables, each object property has a value. To read a property’s value, you simply reference the object name and property name, separated by a period, in any expression—the example you just saw uses stringtest.length. You can change a property’s value using the = operator, just as you can change the assignment of a value to a variable.

The following example sends the browser to a new URL by assigning a new variable to the location.href property:

```
location.href = "http://www.google.com";
```

**NOTE**

The value of an object property can be another object. This is referred to as a child object.

### Understanding Methods

Along with properties, each object can have one or more _methods_. These are functions that work with the object’s data. For example, the following JavaScript statement reloads the current document, as you learned in Chapter 6:

```
location.reload();
```

When you use the `reload()` method, you’re using a method of the `location` object. Like other functions, methods can accept arguments in parentheses and can return values. Each object type in JavaScript has its own list of built-in methods. For example, a list of built-in methods for the Array object can be found at https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/prototype#Methods.

## Using Objects to Simplify Scripting

Although JavaScript’s variables and arrays are versatile ways to store data, sometimes you need a more complicated structure, which is when objects are useful. For example, suppose you are creating a script to work with a business card database that contains names, addresses, and phone numbers for various people.

If you were using regular variables, you would need several separate variables for each person in the database: a name variable, an address variable, and so on. This would be very confusing, not to mention quite lengthy to define.

Arrays would improve things, but only slightly. You could have a names array, an addresses array, and a phone number array. Each person in the database would have an entry in each array. This would be more convenient than many, many individually named variables, but still not perfect.

With objects, you can make the variables that store the database as logical as the physical business cards they are supposed to represent. Each person could be represented by a new `Card` object, which would contain properties for name, address, and phone number. You can even add methods to the object to display or work with the information, which is where the real power of using objects comes into play.

In the following sections, you’ll use JavaScript to create a `Card` object and some properties and methods. Later in this chapter, you’ll use the `Card` object in a script that will be used to display information for several members of this data store you’ve created through the use of objects.

### Defining an Object

The first step in creating an object is to name it and its properties. We’ve already decided to call the object a Card object. Each object will have the following properties:

- name
- email
- address
- phone

The first step in using this object in a JavaScript program is to create a function to make new Card objects. This function is called the constructor for an object. Here is the constructor function for the Card object:

```
function Card(name,email,address,phone) {
this.name = name;
this.email = email;
this.address = address;
this.phone = phone;
}
```

The constructor is a simple function that accepts parameters to initialize a new object and assigns them to the corresponding properties. You can think of it like setting up a template for the object. The Card function in particular accepts several parameters from any statement that calls the function, and then it assigns these parameters as properties of an object. Because the function is called Card, the object created is a Card object.

Notice this is keyword. You’ll use it any time you create an object definition. Use this to refer to the current object—the one that is being created by the function.

### Defining an Object Method

Next, you will create a method to work with the Card object. Because all Card objects will have the same properties, it might be handy to have a function that prints the properties in a neat format. Let’s call this function printCard.

Your printCard function will be used as a method for Card objects, so you don’t need to ask for parameters. Instead, you can use the this keyword again to refer to the current object’s properties. Here is a function definition for the printCard() function:

```
function printCard() {
var name_line = "Name: " + this.name + "<br/>\n";
var email_line = "Email: " + this.email + "<br/>\n";
var address_line = "Address: " + this.address + "<br/>\n";
var phone_line = "Phone: " + this.phone + "<br/>\n";
document.write(name_line, email_line, address_line, phone_line);
}
```
