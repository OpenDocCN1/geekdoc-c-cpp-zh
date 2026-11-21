
Throughout the book we'll walk through what each one means and what it's used for.

If you're running OSX or Linux, you might receive this line in the output:

```
: Could not start watchman; falling back to NodeWatcher for file system events.
```

This means that we don't have a tool called **watchman** installed. This tool helps Angular CLI when it needs to monitor files in your filesystem for changes. If you're running OSX, it's recommended to install it using Homebrew with the following command:

```
: $ brew install watchman
```

If you're on OSX and got an error when running brew, it means that you probably don't have Homebrew installed. Please refer to the page http://brew.sh/ to learn how to install it and try again.

If you're on Linux, you may refer to the page https://ember-cli.com/user-guide/#watchman for more information about how to install watchman.

If you're on Windows instead, you don't need to install anything and Angular CLI will use the native Node.js watcher.

Let's go inside the `angular-hello-world` directory, which the `ng` command created for us and see what has been created:

```
$ cd angular-hello-world
$ ls
..
|-- README.md       // a useful README
|-- angular.json    // angular-cli configuration file
|-- e2e/            // end-to-end tests
|-- node_modules/   // installed dependencies
|-- package-lock.json // npm dependencies lockfile
|-- package.json    // npm configuration
|-- src/            // our application's code
|-- tsconfig.json   // typescript config
`-- tslint.json     // linting config

3 directories, 6 files
```

Below we will show the use of the tree command. The tree command is completely optional. But if you're on OSX it can be installed via brew install tree

For now, the folder we're interested in is src, where we'll put our custom application code. Let's take a look at what was created there:

```
$ cd src
$ tree -F
.
|-- app/
|   |-- app.component.css
|   |-- app.component.html
|   |-- app.component.spec.ts
|   |-- app.component.ts
|   `-- app.module.ts
|-- assets/
|-- browserslist
|-- environments/
|   |-- environment.prod.ts
|   `-- environment.ts
|-- favicon.ico
|-- index.html
|-- karma.conf.js
|-- main.ts
`-- polyfills.ts
|-- styles.css
|-- test.ts
|-- tsconfig.app.json
|-- tsconfig.spec.json
`-- tslint.json

3 directories, 18 files
```

Using your favorite text editor, let's open index.html. You should see this code:

```
code/first-app/angular-hello-world/src/index.html

<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>AngularHelloWorld</title>
  <base href="/">

  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="icon" type="image/x-icon" href="favicon.ico">
</head>
<body>
  <app-root></app-root>
</body>
</html>
```

Let's break it down a bit:

```
code/first-app/angular-hello-world/src/index.html

<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>AngularHelloWorld</title>
  <base href="/">

  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="icon" type="image/x-icon" href="favicon.ico">
</head>
```

If you're familiar with writing HTML files, this first part is straightforward, we're declaring the core structure of the HTML document and a few bits of metadata such as page charset, title and base href.

If we continue to the template body, we see the following:

```
code/first-app/angular-hello-world/src/index.html
10 </head>
11 <body>
12 <app-root></app-root>
13 </body>
14 </html>
```

The app-root tag is where our application will be rendered.

But what is the app-root tag and where does it come from? app-root is a component that is defined by our Angular application. In Angular we can define our own HTML tags and give them custom functionality. The app-root tag will be the “entry point” for our application on the page.

Let's try running this app as-is and then we'll dig in to see how this component is defined.

## Running the application

Before making any changes, let's load our app from the generated application into the browser. Angular CLI has a built in HTTP server that we can use to run our app.

To use it, head back to the terminal, and change directories into the root of our application.

```
$ cd angular-hello-world
$ ng serve
** NG Live Development Server is running on http://localhost:4200. **
// ...
// a bunch of other messages
// ...
Compiled successfully.
```

Our application is now running on localhost port 4200. Let's open the browser and visit:

http://localhost:4200

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_39_0.png)

Note that if you get the message:

```
Port 4200 is already in use. Use '--port' to specify a different port
```

This means that you already have another service running on port 4200. If this is the case you can either:

- shut down the other service
- use the --port flag when running ng serve like this:

```
ng serve --port 9001
```

The above command would change the URL you open in your browser to something like: http://localhost:9001

Another thing to notice is that, on some machines, the domain localhost may not work. You may see a set of numbers such as 127.0.0.1. When you run ng serve it should show you what URL the server is running on, so be sure to read the messages on your machine to find your exact development URL.

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_40_0.png)

Running application

Now that we have the application setup, and we know how to run it, it’s time to start writing some code.

## Making a Component

One of the big ideas behind Angular is the idea of components.

In our Angular apps, we write HTML markup that becomes our interactive application, but the browser only understands a limited set of markup tags; Built-ins like `<select>` or `<form>` or `<video>` all have functionality defined by our browser creator.

What if we want to teach the browser new tags? What if we wanted to have a `<weather>` tag that shows the weather? Or what if we want to create a `<login>` tag that shows a login panel?

This is the fundamental idea behind components: we will teach the browser new tags that have custom functionality attached to them.

> If you have a background in AngularJS 1.X, you can think of components as the new version of directives.

Let's create our very first component. When we have this component written, we will be able to use it in our HTML document using the app-hello-world tag:

```
<app-hello-world></app-hello-world>
```

To create a new component using Angular CLI, we'll use the generate command.

To generate the hello-world component, we need to run the following command:

```
1 $ ng generate component hello-world
2 CREATE src/app/hello-world/hello-world.component.css (0 bytes)
3 CREATE src/app/hello-world/hello-world.component.html (30 bytes)
4 CREATE src/app/hello-world/hello-world.component.spec.ts (657 bytes)
5 CREATE src/app/hello-world/hello-world.component.ts (288 bytes)
6 UPDATE src/app/app.module.ts (414 bytes)
```

So how do we actually define a new Component? A basic Component has two parts:

- 1. A Component decorator
- 2. A component definition class

Let's look at the component code and then take these one at a time. Open up our first TypeScript file: src/app/hello-world/hello-world.component.ts.

```
import { Component, OnInit } from '@angular/core';

@Component({
  selector: 'app-hello-world',
  templateUrl: './hello-world.component.html',
  styleUrls: ['./hello-world.component.css']
})
export class HelloWorldComponent implements OnInit {
  constructor() { }

  ngOnInit() {
  }
}
```

This snippet may seem scary at first, but don't worry. We're going to walk through it step by step.

> Notice that we suffix our TypeScript file with .ts instead of .js The problem is our browser doesn't know how to interpret TypeScript files. To solve this gap, the ng serve command live-compiles our .ts to a .js file automatically.

### Importing Dependencies

The import statement defines the modules we want to use to write our code. Here we're importing two things: Component, and OnInit.

We import Component from the module "@angular/core". The "@angular/core" portion tells our program where to find the dependencies that we're looking for. In this case, we're telling the compiler that "@angular/core" defines and exports two JavaScript/TypeScript objects called Component and OnInit.

Similarly, we import OnInit from the same module. As we'll learn later, OnInit helps us to run code when we initialize the component. For now, don't worry about it.
