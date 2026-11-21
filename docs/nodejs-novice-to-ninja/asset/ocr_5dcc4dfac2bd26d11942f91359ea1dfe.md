Express can upgrade to a compatible version such as 4.17.2 or 4.18.0 but not 5.0.0):

```
{
"name": "express",
"version": "1.0.0",
"description": "Example Express app",
"type": "module",
"main": "index.js",
"scripts": {
"test": "echo \"Error: no test specified\" && exit 1"
},
"author": "Craig Buckler",
"license": "MIT",
"dependencies": {
"express": "^4.17.1"
}
}
```

You'll also find the following:

+   - a new package-lock.json file for npm internal use, which lists all the installed modules
+   - a new node_modules folder, which contains the Express module and all submodules code (around 2MB of files)

# Runtime Dependencies and Development Dependencies

A module such as Express is required for your application to run. It's a **dependency**.

You can also install **development dependencies**, which are typically build tools that are only required on your development PC. Examples include JavaScript bundlers such as Rollup, CSS preprocessors such as Sass, and live reload systems such as Browsersync.

npm presumes a module is a runtime dependency unless you add the --save-dev switch during installation. For example:

```
npm install browser-sync --save-dev
```