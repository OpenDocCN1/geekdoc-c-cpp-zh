After running `npm start`, you will see some output on your screen that will tell you what URL to open to view your app.

If you're ever unclear on how to run a particular sample app, check out the **README.md** in that project's directory. Every sample project contains a `README.md` that will give you the instructions you need to run each app.

# Angular CLI

With a couple of minor exceptions, every project in this book was built on Angular CLI*. Unless specified otherwise, you can use the `ng` commands in each project.

For instance, to run an example you can run `ng serve` (this is, generally, what is run when you type `npm start`). For most projects you can compile them to JavaScript with `ng build` (we'll talk about this more in the first chapter). And you can run end-to-end tests with `ng e2e`, etc.

Without getting too far into the details, Angular CLI is based on Webpack, a tool which helps process and bundle our various TypeScript, JavaScript, CSS, HTML, and image files. **Angular CLI is not a requirement** for using Angular. It's simply a wrapper around Webpack (and some other tooling) that makes it easy to get started.

# Code Blocks and Context

Nearly every code block in this book is pulled from a **runnable code example**, which you can find in the sample code. For example, here is a code block pulled from the first chapter:

```
code/first-app/angular-hello-world/src/app/app.component.ts
----------------------------------------------------------
8 export class AppComponent {
9   title = 'angular-hello-world';
10 }
----------------------------------------------------------
```

Notice that the header of this code block states the path to the file which contains this code: `code/first-app/angular-hello-world/src/app/app.component.ts`.

*https://github.com/angular/angular-cli