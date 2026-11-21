
main.c683e6eda406e8873d7f.bundle.js

Those characters are a hash of the content (and may not match on your computer). If you look at each file, you can see that we have some icons, the `index.html`, `main.js`, a `polyfills.js`, a `vendor.js`, and some `styles.css`. Now all the need to do is upload these to our server.

## Uploading to a Server

There are lots of ways to host your HTML and JavaScript. For this demo, we’re going to use the easiest way possible: now.

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_99_0.png)

If you don’t want to use now, you’re free to use whatever method you want. For instance, you can host sites on Heroku, AWS S3, upload files to your own server via FTP, etc.

The important thing is that the server exposes all of the files in our `dist` folder onto the internet.

## Installing now

We can install now using npm:

```
npm install -g now
```

To deploy a site with now is very easy:

```
cd dist/angular-reddit # change into the dist folder
now
```

The now command should ask you a couple of questions (such as your email address) and you’ll need to check your email and click the link inside.

After you’ve confirmed your account (or if you had one already), now will **upload your code** and then **give you a URL** to view to see your application.

Visit that URL and view your app. If it works, try sending the URL to a friend!

Congratulations! You’ve built and deployed your first Angular app!

## Full Code Listing

We've been exploring many small pieces of code for this chapter. You can find all of the files and the complete TypeScript code for our app in the example code download included with this book.

## Wrapping Up

We did it! We've created our first Angular App. That wasn't so bad, was it? There's lots more to learn: understanding data flow, making AJAX requests, built-in directives, routing, manipulating the DOM etc.

But for now, bask in our success! Much of writing Angular apps is just as we did above:

- 1. Split your app into components
- 2. Create the views
- 3. Define your models
- 4. Display your models
- 5. Add interaction

In the future chapters of this book we'll cover everything you need to write sophisticated apps with Angular.

## Getting Help

Did you have any trouble with this chapter? Did you find a bug or have trouble getting the code running? We'd love to hear from you!

- Come join our community and chat with us on Discord^28
- Email us directly at us@fullstack.io^29

Onward!

## TypeScript

### Angular is built in TypeScript

Angular is built in a JavaScript-like language called TypeScript³⁰.

You might be skeptical of using a new language just for Angular, but it turns out, there are a lot of great reasons to use TypeScript instead of plain JavaScript.

TypeScript isn't a completely new language, it's a superset of ES6. If we write ES6 code, it's perfectly valid and compilable TypeScript code. Here's a diagram that shows the relationship between the languages:

³⁰ http://www.typescriptlang.org/

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_102_0.png)

ES5, ES6, and TypeScript

> **What is ES5? What is ES6?** ES5 is short for “ECMAScript 5”, otherwise known as “regular JavaScript”. ES5 is the normal JavaScript we all know and love. It runs in more-or-less every browser. ES6 is the next version of JavaScript, which we talk more about below.

At the publishing of this book, very few browsers will run ES6 out of the box, much less TypeScript. To solve this issue we have *transpilers* (or sometimes called *transcompiler*). The TypeScript transpiler takes our TypeScript code as input and outputs ES5 code that nearly all browsers understand.

For converting TypeScript to ES5 there is a single transpiler written by the core TypeScript team. However if we wanted to convert ES6 code (not TypeScript) to ES5 there are two major ES6-to-ES5 transpilers: traceur by Google and babel created by the JavaScript community. We're not going to be using either directly for this book, but they're both great projects that are worth knowing about.

We installed TypeScript in the last chapter, but in case you're just starting out in this chapter, you can install it like so:

```
npm install -g typescript
```

TypeScript is an official collaboration between Microsoft and Google. That's great news because with two tech heavyweights behind it we know that it will be supported for a long time. Both groups are committed to moving the web forward and as developers we win because of it.

One of the great things about transpilers is that they allow relatively small teams to make improvements to a language without requiring everyone on the internet upgrade their browser.

One thing to point out: we don't *have* to use TypeScript with Angular2. If you want to use ES5 (i.e. "regular" JavaScript), you definitely can. There is an ES5 API that provides access to all functionality of Angular2. Then why should we use TypeScript at all? Because there are some great features in TypeScript that make development a lot better.

### What do we get with TypeScript?

There are five big improvements that TypeScript bring over ES5:

- types
- classes
- decorators
- imports
- language utilities (e.g. destructuring)

Let's deal with these one at a time.

### Types

The major improvement of TypeScript over ES6, that gives the language its name, is the typing system.

For some people the lack of type checking is considered one of the benefits of using a language like JavaScript. You might be a little skeptical of type checking but I'd encourage you to give it a chance. One of the great things about type checking is that

- 1. it helps when writing code because it can prevent bugs at compile time and
- 2. it helps when reading code because it clarifies your intentions

It's also worth noting that types are optional in TypeScript. If we want to write some quick code or prototype a feature, we can omit types and gradually add them as the code becomes more mature.

TypeScript's basic types are the same ones we've been using implicitly when we write "normal" JavaScript code: strings, numbers, booleans, etc.

Up until ES5, we would define variables with the var keyword, like var fullName;.

The new TypeScript syntax is a natural evolution from ES5, we still use var but now we can optionally provide the variable type along with its name:

```
var fullName: string;
```

When declaring functions we can use types for arguments and return values:

```typescript
function greetText(name: string): string {
  return "Hello " + name;
}
```

In the example above we are defining a new function called greetText which takes one argument: name. The syntax name: string says that this function expects name to be a string. Our code won't compile if we call this function with anything other than a string and that's a good thing because otherwise we'd introduce a bug.

Notice that the greetText function also has a new syntax after the parentheses: : string {. The colon indicates that we will specify the return type for this function, which in this case is a string. This is helpful because 1. if we accidentally return anything other than a string in our code, the compiler will tell us that we made a mistake and 2. any other developers who want to use this function know precisely what type of object they'll be getting.

Let's see what happens if we try to write code that doesn't conform to our declared typing:

```typescript
function hello(name: string): string {
  return 12;
}
```

If we try to compile it, we'll see the following error:

```
$ tsc compile-error.ts
compile-error.ts(2,12): error TS2322: Type 'number' is not assignable to type 'string'.
```

What happened here? We tried to return 12 which is a number, but we stated that hello would return a string (by putting the ): string { after the argument declaration).

In order to correct this, we need to update the function declaration to return a number:

```typescript
function hello(name: string): number {
  return 12;
}
```
