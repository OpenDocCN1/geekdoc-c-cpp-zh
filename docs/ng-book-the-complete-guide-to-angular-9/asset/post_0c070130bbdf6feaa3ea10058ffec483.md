
## Application with Names Working

Congratulations! You've built your first Angular app with components!

Of course, this app is very simple and we'd like to build much more sophisticated applications. Don't worry, in this book we'll show you how to become an expert writing Angular apps. In fact, in this chapter we're going to build a voting-app (think Reddit or Product Hunt). This app will feature user interaction, and even more components!

But before we start building a new app, let's take a closer look at how Angular apps are bootstrapped.

## Bootstrapping Crash Course

Every app has a main entry point. This application was built using Angular CLI (which is built on a tool called Webpack). We run this app by calling the command:

```
ng serve
```

ng will look at the file angular.json to find the entry point to our app. Let's trace how ng finds the components we just built.

At a high level, it looks like this:

- angular.json specifies a "main" file, which in this case is main.ts
- main.ts is the entry-point for our app and it bootstraps our application
- The bootstrap process boots an Angular module – we haven't talked about modules yet, but we will in a minute
- We use the AppModule to bootstrap the app. AppModule is specified in src/app/app.module.ts
- AppModule specifies which component to use as the top-level component. In this case it is AppComponent
- AppComponent has <app-user-list> tags in the template and this renders our list of users.

For now the thing we want to focus on is the Angular module system: NgModule.

Angular has a powerful concept of modules. When you boot an Angular app, you're not booting a component directly, but instead you create an NgModule which points to the component you want to load.

Take a look at this code:

```
code/first-app/angular-hello-world/src/app/app.module.ts

@NgModule({
  declarations: [
    AppComponent,
    HelloWorldComponent,
    UserItemComponent,
    UserListComponent
  ],
  imports: [
    BrowserModule
  ],
  providers: [],
  bootstrap: [AppComponent]
})
export class AppModule { }
```

The first thing we see is an @NgModule decorator. Like all decorators, this @NgModule( ... ) code adds metadata to the class immediately following (in this case, AppModule).

Our @NgModule decorator has four keys: declarations, imports, providers, and bootstrap.

### declarations

declarations specifies the components that are defined in this module. This is an important idea in Angular:

You have to declare components in a **NgModule** before you can use them in your templates.

You can think of an NgModule a bit like a “package” and declarations states what components are “owned by” this module.

You may have noticed that when we used ng generate, the tool automatically added our components to this declarations list! The idea is that when we generated a new component, the ng tool assumed we wanted it to belong to the current NgModule.

### imports

imports describes which *dependencies* this module has. We’re creating a browser app, so we want to import the BrowserModule.

If your module depends on other modules, you list them here.

> import vs. imports?
> 
> You might be asking the question, “What’s the difference between importing a class at the top of the file and putting a module in imports?”
> 
> The short answer is that you put something in your NgModule’s imports if you’re going to be using it in your templates or with *dependency injection*. We haven’t talked about *dependency injection*, but rest assured, we will.

### providers

providers is used for dependency injection. So to make a service available to be injected throughout our application, we will add it here.

Learn more about this in the section on Dependency Injection.

### bootstrap

bootstrap tells Angular that when this module is used to bootstrap an app, we need to load the AppComponent component as the top-level component.

## Expanding our Application

Now that we know how to create a basic application, let’s build our Reddit clone. Before we start coding, it’s a good idea to look over our app and break it down into its logical components.

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_64_0.png)

### Application with data

We're going to make two components in this app:

- 1. The overall application, which contains the form used to submit new articles (marked in magenta in the picture).
- 2. Each article (marked in mint green).

In a larger application, the **form** for submitting articles would probably become its own component. However, having the form be its own component makes the data passing more complex, so we're going to simplify in this chapter and have only two components.

For now two components will work fine, but we'll learn how to deal with more sophisticated data architectures in later chapters of this book.

But first thing's first, let's generate a new application by running the same `ng new` command we ran before to create a new application passing it the name of the app we want to create (here, we'll create an application called angular-reddit):

```
ng new angular-reddit
```

We've provided a completed version of our `angular-reddit` in the example code download. If you ever need more context, be sure to check it out to see how everything fits together.

### Adding CSS

First thing we want to do is add some CSS styling so that our app isn't completely unstyled.

If you're building your app from scratch, you'll want to copy over a few files from our completed example in the first_app/angular-reddit folder.

Copy:

- src/index.html
- src/styles.css
- src/app/vendor
- src/assets/images

into your application's folder.

For this project we're going to be using Semantic-UI^19 to help with the styling. Semantic-UI is a CSS framework, similar to Zurb Foundation^20 or Twitter Bootstrap^21. We've included it in the sample code download so all you need to do is copy over the files specified above.

## The Application Component

Let's now build a new component which will:

- 1. store our current list of articles
- 2. contain the form for submitting new articles.

We can find the main application component on the src/app/app.component.ts file. Let's open this file. Again, we'll see the same initial contents we saw previously.

```
code/first-app/angular-reddit/src/app/app.component.ts

import { Component } from '@angular/core';

@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})
export class AppComponent {
  title = 'angular-reddit';
}
```

Notice that the `title` property was automatically generated for us on the AppComponent. Remove that line, because we aren't using the component title.

Below we're going to be submitting new links that have a 'title', which could be confused with the AppComponent `title` that was auto-generated by Angular CLI. Keep in mind that the form 'title' is a separate form field from the 'title' in the links below.

Let's change the template a bit to include a form for adding links. We'll use a bit of styling from the semantic-ui package to make the form look a bit nicer:

```
code/first-app/angular-reddit/src/app/app.component.html

<form class="ui large form segment">
  <h3 class="ui header">Add a Link!</h3>

  <div class="field">
    <label for="title">Title:</label>
    <input name="title" id="title">
  </div>
  <div class="field">
    <label for="link">Link:</label>
    <input name="link" id="link">
  </div>
</form>
```

We're creating a template that defines two `input` tags: one for the `title` of the article and the other for the `link` URL.

When we load the browser you should see the rendered form:

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_68_0.png)

### Form

### Adding Interaction

Now we have the form with input tags but we don't have any way to submit the data. Let's add some interaction by adding a submit button to our form.

When the form is submitted, we'll want to call a function to create and add a link. We can do this by adding an interaction event on the `<button />` element.

We tell Angular we want to respond to an event by surrounding the event name in parentheses (). For instance, to add a function call to the `<button />` onClick event, we can pass it through like so:
