
The development of ECMAScript version 4 was mired by disagreements on TC-39 over the direction the language should take. Some members believed the language needed lots of big changes to make it more robust, while others thought it only needed minor changes. Many new features were proposed, but were often felt to be overly ambitious or too difficult to implement in browsers. After many years without progress, version 4 was eventually abandoned, and the working party skipped over this version and went straight on to developing version 5. It was agreed that this needed a slimmed down specification that could actually be implemented, and it was finally published in December 2009. ECMAScript version 5 added many new features to the language, but it was far less ambitious than the ill-fated version 4. Despite this, some of these features took a long time to be fully supported by browser JavaScript engines.

After ES5 was published, work started on a new standard that was codenamed “Harmony”. The idea with Harmony was to outline all the desirable features for the next versions of JavaScript. It would take another six years, but eventually most of these features made it into ECMAScript version 6, although some of them were put off until version 7 or later.

In 2015, TC-39 decided to adopt a new approach and start publishing a new specification every year, with the version named after the year it was published. This meant that only the features that had been approved would make it into the specification for that year. As a result, ECMAScript version 6 was renamed ECMAScript 2015 when it was published in June 2015 and it added some major new features to the language. The plan is to release a new version in June of each year so the language evolves slowly as new features are added in a more gradual way; rather than making drastic additions every five or so years. This means ES2015 will probably be the last version of JavaScript to have such a large number of new features and make significant changes to the language. In fact, version 7, or ECMAScript 2016, was published in June 2016 and only added two new features to the previous version.

In this book we’ll refer to ES2015 as ES6, as this is what it’s most commonly called. The code examples will use the most up-to-date syntax, with a note to say which version of ECMAScript introduced a particular feature.

We’ll also assume you’re using a modern browser (try to update to the latest version of whichever is your favorite).2

## The Future of JavaScript

These are exciting times for JavaScript as it's used for more and more applications beyond simply making web pages interactive. There's been a huge rise in the use of Single Page Applications (SPAs), which run in the browser and rely heavily on JavaScript. The next iteration of these are Progressive Web Apps (PWAs) that use web technologies to create applications that behave like a native app on a mobile device, but without being installed from an app store. HTML5 games that use JavaScript extensively are also becoming increasingly popular, especially as the graphical ability of browsers continues to improve.

JavaScript and HTML5 technologies can be used to develop browser extensions, Windows desktop widgets and Chrome OS applications. Many non-web-related applications also use JavaScript as their scripting language. It can be used to add interactivity to PDF documents, interact with a database, and even control household appliances!

It certainly seems like JavaScript has a bright future. There are many more exciting new features under discussion that will hopefully make it into future versions of JavaScript and help to make it a more powerful and expressive language. As the web platform continues to evolve and mature, and its usage grows beyond the browser, JavaScript is sure to remain a central part of future developments in technology.

## A Ninja Programming Environment

If you're going to be a JavaScript programmer, you're going to need some tools. It is possible to write and run JavaScript programs using just a browser, but in order to get the most out of this book, you'll need a text editor for writing and editing your programs and a JavaScript engine to run them in. This means you'll need a modern, an up-to-date browser, and an installation of the latest version of Node.

2. You can see a chart that shows which features have been implemented in different browsers at http://kangax.github.io/compat-table/es2016plus/.

I was a little apprehensive about suggesting that Node be installed at the start of the book when we are still covering the basics of learning JavaScript. But after a lot of consideration, I think it’s the best thing to do for the following reasons:

- 1. A lot of online tutorials require you to have Node installed. I don’t think I’ll be doing you any favors by leaving you unable to follow these tutorials without a Node installation.
- 2. Node allows you to use most of the latest features in the language, whereas some of them won’t work in browsers.
- 3. You’ll be able to install a huge variety of tools and code libraries using npm (The Node Package Manager), which is currently the largest code repository in the world.
- 4. Node can be used to install Babel³, a transpiler that will convert code written in the latest version of JavaScript into code that will run in most browsers.

If you don’t want to install Node at this point (or you are unable to, for whatever reason), then it will still be possible to run most of the code examples in the book. There are also a number of online options that will let you use the latest version of JavaScript.

## Installing Node

There are two options for installing Node: The installer or Node Version Manager.

## Node Installer

If you use Windows or Mac OS, then you can use the Node Installer⁴ to do all the installation for you — all you need to do is download it and follow the instructions.

## Node Version Manager

The other option is to use the Node Version Manager (nvm). An advantage of using nvm is that it allows you to install multiple versions of Node and makes it easy to quickly update your installation to the latest version. Unfortunately, nvm doesn't support Windows, but can be installed on a Mac or Linux. To download and install nvm, just follow the two-step process outlined below:

## The Command Line

If you're not familiar with running apps and tools from the command line, then don't worry, it's not that difficult. It might seem strange at first, but after a while, you'll soon be wondering how you coped without it!

You can find this on Mac OS in Applications > Utilities > Terminal, or use Spotlight to search for Terminal. Type the command into this window and hit Return to run it.

On Windows, you access it by entering cmd in the Start menu.

If you're using Linux, I assume you're already comfortable with opening and using the command line!

## Step 1: Install Build Tools

If you have a Mac, you'll need to install the Xcode command line tools by running the following command:

```
xcode-select --install
```

If you're using Linux, you'll need to install the “build-essential” package. This can be done by running the following commands on Debian-based distros (use your package manager of choice with other distros):

```
sudo apt-get update
sudo apt-get install build-essential
```

## Step 2: Install nvm

To install nvm, simply run the following command:

```
curl -o- \
 https://raw.githubusercontent.com/creationix/nvm/v0.31.0/\
 install.sh \
 | bash
```

Now that nvm is installed, you'll need to reload your shell, before you can install Node. This can be done using the following command in Mac OS:

```
. ~/.bash_profile
```

Or by using the following command in Linux:

```
. ~/.bashrc
```

Now you can install the latest version of Node with the following command:

```
nvm install node
```

You might have to wait a while for everything to download and install, but once it's finished, you can check everything is working properly by entering the following command:

```
node -v
```

This returns the version number of Node that is installed.

You can use nvm to install multiple different versions of Node, as well as using it to switch from one version to the other. 5.

5. You can find out more about it by reading https://www.sitepoint.com/quick-tip-multiple-versions-node-nvm/
