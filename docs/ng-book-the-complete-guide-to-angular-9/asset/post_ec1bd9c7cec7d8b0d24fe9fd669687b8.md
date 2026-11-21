
This Report works by adding lines and then calling run to print out the lines:

```
var r: Report = new Report(['First line', 'Second line']);
r.run();
```

Running this should show:

```
First line
Second line
```

Now let's say we want to have a second report that takes some headers and some data but we still want to reuse how the Report class presents the data to the user.

To reuse that behavior from the Report class we can use inheritance with the extends keyword:

```
class TabbedReport extends Report {
    headers: Array<string>;

    constructor(headers: string[], values: string[][]) {
        super(values);
        this.headers = headers;
    }

    run() {
        console.log(this.headers);
        super.run();
    }
}
```

```
var headers: string[] = ["Name"];
var data: string[][] = [['Alice Green', 'Paul Pfifer', 'Louis Blakenship']];
var r: TabbedReport = new TabbedReport(headers, data)
r.run();
```

## Utilities

ES6, and by extension TypeScript provides a number of syntax features that make programming really enjoyable. Two important ones are:

- fat arrow function syntax
- template strings

## Fat Arrow Functions

Fat arrow => functions are a shorthand notation for writing functions.

In ES5, whenever we want to use a function as an argument we have to use the function keyword along with {} braces like so:

```
1 // ES5-like example
2 var data = ['Alice Green', 'Paul Pfifer', 'Louis Blakenship'];
3 data.forEach(function(line) { console.log(line); });
```

However with the => syntax we can instead rewrite it like so:

```
1 // Typescript example
2 var data: string[] = ['Alice Green', 'Paul Pfifer', 'Louis Blakenship'];
3 data.forEach((line) => console.log(line));
```

Parentheses are optional when there's only one parameter. The => syntax can be used both as an expression:

```
1 var evens = [2,4,6,8];
2 var odds = evens.map(v => v + 1);
```

Or as a statement:

```
data.forEach( line => {
  console.log(line.toUpperCase())
});
```

One important feature of the => syntax is that it shares the same this as the surrounding code. This is **important** and different than what happens when you normally create a function in JavaScript. Generally when you write a function in JavaScript that function is given its own this. Sometimes in JavaScript we see code like this:

```
var nate = {
  name: "Nate",
  guitars: ["Gibson", "Martin", "Taylor"],
  printGuitars: function() {
    var self = this;
    this.guitars.forEach(function(g) {
      // this.name is undefined so we have to use self.name
      console.log(self.name + " plays a " + g);
    });
  }
};
```

Because the fat arrow shares this with its surrounding code, we can instead write this:

```
var nate = {
  name: "Nate",
  guitars: ["Gibson", "Martin", "Taylor"],
  printGuitars: function() {
    this.guitars.forEach( (g) => {
      console.log(this.name + " plays a " + g);
    });
  }
};
```

Arrows are a great way to cleanup your inline functions. It makes it even easier to use higher-order functions in JavaScript.

## Template Strings

In ES6 new template strings were introduced. The two great features of template strings are

- 1. Variables within strings (without being forced to concatenate with +) and
- 2. Multi-line strings

### Variables in strings

This feature is also called “string interpolation.” The idea is that you can put variables right in your strings. Here’s how:

```
1 var firstName = "Nate";
2 var lastName = "Murray";
3
4 // interpolate a string
5 var greeting = `Hello ${firstName} ${lastName}`;
6
7 console.log(greeting);
```

Note that to use string interpolation you must enclose your string in backticks not single or double quotes.

### Multiline strings

Another great feature of backtick strings is multi-line strings:

```
var template = `
<div>
    <h1>Hello</h1>
    <p>This is a great website</p>
</div>
`
// do something with `template`
```

Multiline strings are a huge help when we want to put strings in our code that are a little long, like templates.

## Wrapping up

There are a variety of other features in TypeScript/ES6 such as:

- Interfaces
- Generics
- Importing and Exporting Modules
- Decorators
- Destructuring

We'll be touching on these concepts as we use them throughout the book, but for now these basics should get you started.

Let's get back to Angular!

## How Angular Works

In this chapter, we’re going to talk about the high-level concepts of Angular. We’re going to take a step back so that we can see how all the pieces fit together.

> If you’ve used AngularJS 1.x, you’ll notice that Angular has a new mental-model for building applications. Don’t panic! As AngularJS 1.x users ourselves we’ve found Angular to be both straightforward and familiar. A little later in this book we’re going to talk specifically about how to convert your AngularJS 1.x apps to Angular.

In the chapters to follow, we won’t be taking a deep dive into each concept, but instead we’re going to give an overview and explain the foundational ideas.

The first big idea is that an Angular application is made up of Components. One way to think of Components is a way to teach the browser new tags. If you have an Angular 1 background, Components are analogous to directives in AngularJS 1.x (it turns out, Angular has directives too, but we’ll talk more about this distinction later on).

However, Angular Components have some significant advantages over AngularJS 1.x directives and we’ll talk about that below. First, let’s start at the top: the Application.

## Application

An Angular Application is nothing more than a tree of Components.

At the root of that tree, the top level Component is the application itself. And that’s what the browser will render when “booting” (a.k.a bootstrapping) the app.

One of the great things about Components is that they’re composable. This means that we can build up larger Components from smaller ones. The Application is simply a Component that renders other Components.

Because Components are structured in a parent/child tree, when each Component renders, it recursively renders its children Components.

For example, let's create a simple inventory management application that is represented by the following page mockup:

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_121_0.png)

## Inventory Management App

Given this mockup, to write this application the first thing we want to do is split it into components.

In this example, we could group the page into three high level components

- 1. The Navigation Component
- 2. The Breadcrumbs Component
- 3. The Product List Component

## The Navigation Component

This component would render the navigation section. This would allow the user to visit other areas of the application.

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_122_0.png)

Navigation Component

## The Breadcrumbs Component

This would render a hierarchical representation of where in the application the user currently is.

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_122_1.png)

Breadcrumbs Component

## The Product List Component

The Products List component would be a representation of a collection of products.

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_122_2.png)

Product List Component

Breaking this component down into the next level of smaller components, we could say that the Product List is composed of multiple Product Rows.

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_123_0.png)

## Product Row Component

And of course, we could continue one step further, breaking each Product Row into smaller pieces:

- the **Product Image** component would be responsible for rendering a product image, given its image name
- the **Product Department** component would render the department tree, like _Men > Shoes > Running Shoes_
- the **Price Display** component would render the price. Imagine that our implementation customizes the pricing if the user is logged in to include system-wide tier discounts or include shipping for instance. We could implement all this behavior into this component.

Finally, putting it all together into a tree representation, we end up with the following diagram:
