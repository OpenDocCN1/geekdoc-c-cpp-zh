# ## Defining an Object

The first step in creating an object is to name it and its properties. We’ve already decided to call the object a Card object. Each object will have the following properties:

+   - name
+   - email
+   - address
+   - phone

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

# ## Defining an Object Method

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