The JSON representation of this same object is then:

```
{
	"name": "Nicholas",
	"age": 29
}
```

There are a couple of differences from the JavaScript example. First, there is no variable declaration (variables don’t exist in JSON). Second, there is no trailing semicolon (not needed since this isn’t a JavaScript statement). Once again, the quotes around the property name are required to be valid JSON. The value can be any simple or complex value, allowing you to embed objects within objects, such as:

```
{
	"name": "Nicholas",
	"age": 29,
	"school": {
		"name": "Merrimack College",
		"location": "North Andover, MA"
	}
}
```

This example embeds school information into the top-level object. Even though there are two properties called “name”, they are in two different objects and so are allowed. You do want to avoid having two properties of the same name in the same object.

Unlike JavaScript, object property names in JSON must always be double-quoted. It’s a common mistake to hand-code JSON without these double quotes or using single quotes.

# ## Arrays

The second complex type in JSON is the array. Arrays are represented in JSON using array literal notation from JavaScript. For example, this is an array in JavaScript:

```
var values = [25, "hi", true];
```

You can represent this same array in JSON using a similar syntax:

```
[25, "hi", true]
```

Note once again the absence of a variable or a semicolon. Arrays and objects can be used together to represent more complex collections of data, such as:

```
{
	"title": "Professional JavaScript",
	"authors": [
		"Nicholas C. Zakas"
	],
	edition: 3,
	year: 2011
}
```