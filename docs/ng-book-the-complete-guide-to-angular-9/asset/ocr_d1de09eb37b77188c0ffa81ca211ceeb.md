![](bbox=[0.11, 0.11, 0.16, 0.16])

You can find the code for this example in code/conversion/hybrid.

To run it, run:

```
1 npm install
2 npm start
```

Then open your browser to http://localhost:4200 – note that this is a **different URL** than the pure-AngularJS 1 app above.

# ## Hybrid Project Structure

The first step to creating a hybrid app is to make sure you have both ng1 and ng2 loaded as dependencies. Everyone’s situation is going to be slightly different.

In this example we’ve vendored the AngularJS 1 libraries (in js/vendor) and we’re loading the Angular libraries from npm.

In your project, you might want to vendor them both, use bower¹⁶⁶, etc. However, using npm is very convenient for Angular, and so we suggest using npm to install Angular.

One of the first challenges we face when making a hybrid app is ensuring our build-process can support both JavaScript and TypeScript files, as well as resolving our assets, type-definitions, and so on.

Here we’re using Angular CLI (which is based on Webpack) in order to build this app. We’ll describe the specific steps necessary to get our app running within Angular CLI, but if you have an existing build process, it might take some additional work to get it in order.

# ## Dependencies with package.json

You install dependencies with npm using the package.json file. Here’s our package.json for the hybrid example:

¹⁶⁶http://bower.io/