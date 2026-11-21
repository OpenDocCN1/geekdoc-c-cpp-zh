The last line in this file is what boots our AppModule and subsequently boots our Angular app.

Because this app was written with angular-cli, we can use the ng tool to run the app by running ng serve.

That said, it can be tricky to understand what’s going on there. When we run our app with ng serve this is what happens:

+   - ng serve looks at .angular-cli.json which specifies main.ts as our entry point (and index.html as our index file)
+   - main.ts bootstraps AppModule
+   - AppModule specifies that AppComponent is the top level component
+   - ... and then AppComponent renders the rest of our app!

# # The Completed Project

To try it out, change into the project directory and type:

```
npm install
ng serve
```

Now we have all the pieces we need for the working project!

Here’s what it will look like when we’re done: