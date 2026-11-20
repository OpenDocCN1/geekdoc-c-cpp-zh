
- Google's Closure29

- UglifyJS30

These tools can also change variable and function names to single letters. This is often referred to as code obfuscation as it can make the code more difficult to read. They will also try to employ optimizations to make the code run faster. For example, here is the myMaths object we created at the start of this chapter after it has been converted to ES5 and then minified using UglifyJS:

```javascript
var myMaths={square:function(n){return n*n},sum:function(n,t){return t&&(n=n.map(t)),n.reduce(function(n,t){return n+t})},mean:function(n){return this.sum(n)/n.length},variance:function(n){return this.sum(n,n.length-this.square(this.mean(n))}};
```

As you can see, it is significantly smaller in size, but much more difficult to read and make sense of!

Minifying your code can have a major effect on the overall size of your files, making them download and run faster. It also means that your code can use descriptive naming conventions and be well-commented, as these will be stripped away by the minifier tools. As a general rule, you should aim to use well-commented and descriptive code in development and minified code in production (since there's no need for end users to read comments).

Files can also be compressed on the server using a file-compression tool such as gzip, which can have a dramatic effect reducing the file size. Using both minification and compression in production means that JavaScript files are a mere fraction of their original size, making them much quicker to download.

## Folder Structure

As your application gets larger, you will need to start thinking about having a more structured approach to organizing your files. You can organize your files in any way you like, but there are some conventions that are often used for directory names that are worth knowing about.

## Root Files

In the root of any folder structure you will find a file called `index.html`. This is traditionally the page that a web browser will load by default, although it is possible to instruct it to load *any* file by programming how the server responds to requests.

For small projects, such as most of the examples in this book, it is usually okay to put *all* the JavaScript into a single file in the root directory. It is usually called `main.js`, `index.js`, `app.js` or something similar. As a project gets bigger, you'll find that it helps to separate different parts of functionality into different modules then use this file as an *entry-point* for loading any modules. You might also want to move all of your JavaScript into a separate folder, called `js`, `scripts` or something similar.

In a similar way, it is customary to have a single CSS file in the root directory or keep multiple CSS files saved in a folder called `CSS`, `stylesheets` or similar.

## src folder

Code that needs to be transpiled is often placed inside a folder called `src` (short for "source"). The transpiler can then compile the JavaScript code into a single file in a different location (usually this is either the root directory or the `dist` folder).

## dist folder

The output of any transpiled code from the `src` folder is usually placed inside a folder called `dist` (short for "distribution"). This is the only part of the application code that is actually distributed when it is deployed. Even though there might be many different files inside the src folder, the result of transpilation means there is usually only a single JavaScript file inside the dist folder, usually called bundle.js or bundle.min.js if it has also been minified.

## lib folder

Any modules are usually stored in a folder called lib (short for “library”) that is usually placed inside the src folder. Third-party libraries are often placed inside a folder called vendor, although they are sometimes also placed inside the lib folder.

> **Third-Party Code**
>
> Any third-party code installed using npm will be installed into a directory called `node_modules`. This can be configured to use a different folder name, but for consistency it is best to stick to this convention.

If you only use a small number of modules, you can just keep them all in the root of the lib directory, but as the size of your application grows, you might need to start thinking about how to organize the modules into separate folders.

## Organization By Type

This structure has folders for the different types of file that will be used in your project such as JavaScript, CSS, Images and Tests. All your JavaScript files then go in the JS folder, all your stylesheet files go in the CSS folder, all your HTML files go in the views folder etc.

A typical folder structure based on type might look like the following:

- src
  - CSS
  - JS
  - views
  - tests
- dist
  - index.html
  - bundle.min.js
- package.json
- node_modules
- README

## Modular Organization

This structure groups files by _feature_ rather than _type_. So instead of placing all the JavaScript files in one place (based on type), we would put all the files associated with a certain feature together in a single folder. So all the JavaScript files, stylesheets, views and tests associated with feature X would go in a folder called `featureX`, for example.

There are a number of advantages to this approach, particularly in big projects:

- It keeps all the code related to that particular feature all in one place, making it easy to find.
- It's extensible – modules can grow to incorporate their own file structure and sub-directories as required.
- It allows developers to work on a specific feature without affecting another feature. This is particularly useful when you're working in teams.
- The modular nature of this approach makes it easy to switch one feature for another, without affecting the rest of the project.
- Each module is self-contained, making them easy to test.

A typical modular folder structure might look like the following:

- src
  - index.html
  - lib
    - app
      - app.js
      - app.css
      - app.test.js
    - moduleA
      - moduleA.html
      - moduleA.js
      - moduleA.css
      - moduleA.test.js
    - moduleB
      - moduleB.html
      - moduleB.js
      - moduleB.css
      - moduleB.test.js
- dist
  - index.html
  - bundle.min.js
- package.json
- node_modules
- README

Note that the app folder is for *shared* resources that are used by the main application itself.

Note also that inside each module’s directory, you might begin to have sub-directories for JavaScript, CSS and tests rather than single files, if the modules start to become large themselves.

## Start Small

Personally I would recommend that you start any project with just the root files: *index.html*, *main.js* and *main.css*.

As the project starts to grow, you could progress using an application folder to place the application specific JavaScript and CSS code, as well as any tests and HTML views.

If you start to transpile your code, you should consider keeping your original code in a *src* directory and transpiling the code into a *dist* directory.

If the project grows further still, you might begin to separate the code into separate modules that require their own folders, particularly if the project is being worked on by a team of developers.

The important thing when choosing a directory structure is that it works for you and remains consistent. Also remember that your code structure will have to fit in with any third-party tools that you choose to use. Most tools will allow you to configure the directory structure to suit your needs, although sometimes it's easier to stick to the conventions that they used.

## Webpack

Webpack is a module bundler that takes all the JavaScript files used in your project and bundles them altogether in one file.

Webpack also uses the concept of “loaders”, which allows you to perform tasks such as:

- Transpiling code
- Minifying code
- Linting code
- Testing code
- Compiling CSS preprocessor files (such as Sass, Less or Stylus) into standard CSS files.

Webpack’s loaders also let you compile multiple CSS and image files into a single destination folder. It’s also possible to write your own loader file to automate a specific task.

Webpack is an important tool for managing a modern JavaScript project and getting it ready for deployment. We’re going to have a look at how to install Webpack, as well as a few examples of how to use it. We’ll only be focusing on bundling JavaScript files in these examples, but you can see how to do the same with your CSS by checking out the documentation.

## A Webpack Example

To get started, we need to create a new folder called webpack-example, then navigate to that folder in the terminal and create a package.json file:
