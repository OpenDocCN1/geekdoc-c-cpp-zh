
code/first-app/angular-reddit/src/app/article/article.component.ts

```
export class ArticleComponent implements OnInit {
  @HostBinding('attr.class') cssClass = 'row';
  votes: number;
  title: string;
  link: string;

  constructor() {
    this.title = 'Angular';
    this.link = 'http://angular.io';
    this.votes = 10;
  }

  voteUp() {
    this.votes += 1;
  }

  voteDown() {
    this.votes -= 1;
  }

  ngOnInit() {
  }
}
```

Here we create four properties on ArticleComponent:

- cssClass - the CSS class we want to apply to the "host" of this component
- votes - a number representing the sum of all upvotes, minus the downvotes
- title - a string holding the title of the article
- link - a string holding the URL of the article

We want each app-article to be on its own row. We're using Semantic UI, and Semantic provides a CSS class for rows called row.

*http://semantic-ui.com/collections/grid.html

In Angular, a component host is the element this component is attached to. We can set properties on the host element by using the @HostBinding() decorator. In this case, we’re asking Angular to keep the value of the host elements class to be in sync with the property cssClass.

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_78_0.png)

We import HostBinding from the package @angular/core. For instance we can add HostBinding like this:

```
import { Component, HostBinding } from '@angular/core';
```

By using @HostBinding() the host element (the app-article tag) we want to set the class attribute to have “row”.

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_78_1.png)

Using the @HostBinding() is nice because it means we can encapsulate the app-article markup within our component. That is, we don’t have to both use an app-article tag and require a class=“row” in the markup of the parent view. By using the @HostBinding decorator, we’re able to configure our host element from within the component.

In the constructor() we set some default attributes:

code/first-app/angular-reddit/src/app/article/article.component.ts

```
constructor() {
    this.title = 'Angular';
    this.link = 'http://angular.io';
    this.votes = 10;
}
```

And we define two functions for voting, one for voting up voteUp and one for voting down voteDown:

```
voteUp() {
  this.votes += 1;
}

voteDown() {
  this.votes -= 1;
}
```

In voteUp we increment this.votes by one. Similarly we decrement for voteDown.

## Using the app-article Component

In order to use this component and make the data visible, we have to add a <app-article></app-article> tag somewhere in our markup.

In this case, we want the AppComponent to render this new component, so let's update the code in that component. Add the <app-article> tag to the AppComponent's template right after the closing </form> tag:

```
<button (click)="addArticle(newtitle, newlink)"
class="ui positive right floated button">
Submit link
</button>
</form>

<div class="ui grid posts">
<app-article>
</app-article>
</div>
```

If we generated the ArticleComponent using Angular CLI (via ng generate component), by default it should have "told" Angular about our app-article tag (more on that below). However, if we created this component "by hand" and we reload the browser now, we might see that the <app-article> tag wasn't compiled. Oh no!

Whenever hitting a problem like this, the first thing to do is open up your browser's developer console. If we inspect our markup (see screenshot below), we can see that the app-article tag is on our page, but it hasn't been compiled into markup. Why not?

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_80_0.png)

## Unexpanded tag when inspecting the DOM

This happens because the AppComponent component doesn't know about the ArticleComponent component yet.

> **Angular 1 Note:** If you've used Angular 1 it might be surprising that our app doesn't know about our new app-article component. This is because in Angular 1, directives match globally. However, in Angular you need to explicitly specify which components (and therefore, which selectors) you want to use.

On the one hand, this requires a little more configuration. On the other hand, it's great for building scalable apps because it means we don't have to share our directive selectors in a global namespace.

In order to tell our AppComponent about our new ArticleComponent component, we need to add the ArticleComponent to the list of declarations in this NgModule.

We add ArticleComponent to our declarations because ArticleComponent is part of this module (AppModule). However, if ArticleComponent were part of a different module, then we might import it with imports.

We'll discuss more about NgModules later on, but for now, know that when you create a new component, you have to put in a declarations in NgModules.

code/first-app/angular-reddit/src/app/app.module.ts

```
import { AppComponent } from "./app.component";
import { ArticleComponent } from "./article/article.component";
@NgModule({
  declarations: [
    AppComponent,
    ArticleComponent // <-- added this
  ],
```

- importing ArticleComponent and then
- Adding ArticleComponent to the list of declarations

After you've added ArticleComponent to declarations in the NgModule, if we reload the browser we should see the article properly rendered:

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_82_0.png)

Rendered ArticleComponent component

However, clicking on the vote up or vote down links will cause the page to reload instead of updating the article list.

JavaScript, by default, propagates the click event to all the parent components. Because the click event is propagated to parents, our browser is trying to follow the empty link, which tells the browser to reload.

To fix that, we need to make the click event handler to return false. This will ensure the browser won't try to refresh the page. Let's update our code so that each of the functions voteUp() and voteDown() return a boolean value of false (tells the browser not to propagate the event upwards):

```
voteDown(): boolean {
  this.votes -= 1;
  return false;
}
// and similarly with `voteUp()`
```

Now when we click the links we'll see that the votes increase and decrease properly without a page refresh.

## Rendering Multiple Rows

Right now we only have one article on the page and there's no way to render more, unless we paste another `<app-article>` tag. And even if we did that all the articles would have the same content, so it wouldn't be very interesting.

## Creating an Article class

A good practice when writing Angular code is to try to isolate the data structures we are using from the component code. To do this, let's create a data structure that represents a single article. Let's add a new file `article.model.ts` to define an `Article` class that we can use.

code/first-app/angular-reddit/src/app/article/article.model.ts

```
export class Article {
  title: string;
  link: string;
  votes: number;

  constructor(title: string, link: string, votes?: number) {
    this.title = title;
    this.link = link;
    this.votes = votes || 0;
  }
}
```

Here we are creating a new class that represents an `Article`. Note that this is a plain class and not an Angular component. In the Model-View-Controller pattern this would be the Model.

Each article has a title, a link, and a total for the votes. When creating a new article we need the title and the link. The votes parameter is optional (denoted by the ? at the end of the name) and defaults to zero.

Now let's update the ArticleComponent code to use our new Article class. Instead of storing the properties directly on the ArticleComponent component let's store the properties on an instance of the Article class.

### First let's import the class:

code/first-app/angular-reddit/src/app/article/article.component.ts

```
import { Article } from './article.model';
```

### Then let's use it:

code/first-app/angular-reddit/src/app/article/article.component.ts

```
export class ArticleComponent implements OnInit {
  @HostBinding('attr.class') cssClass = 'row';
  article: Article;
  constructor() {
    this.article = new Article(
      'Angular',
      'http://angular.io',
      10);
  }
  ngOnInit() {
  }
}
```

Notice what we've changed: instead of storing the title, link, and votes properties directly on the component, we're storing a reference to an article. What's neat is that we've defined the type of article to be our new Article class.

When it comes to voteUp (and voteDown), we don't increment votes on the component, but rather, we need to increment the votes on the article.

However, this refactoring introduces another change: we need to update our view to get the template variables from the right location. To do that, we need to change our
