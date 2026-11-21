```
<button (click)="addArticle(newtitle, newlink)"
    class="ui positive right floated button">
    Submit link
</button>
```

Now, when the button is clicked, it will call a function called addArticle(), which we need to define on the AppComponent class. Let's do that now:

code/first-app/angular-reddit/src/app/app.component.ts

```
export class AppComponent {
  addArticle(title: HTMLInputElement, link: HTMLInputElement): boolean {
    console.log(`Adding article title: ${title.value} and link: ${link.value}`);
    return false;
  }
}
```

With the addArticle() function added to the AppComponent and the (click) event added to the <button /> element, this function will be called when the button is clicked. Notice that the addArticle() function can accept two arguments: the title and the link arguments. We need to change our template button to pass those into the call to addArticle().

We do this by populating a template variable by adding a special syntax to the input elements on our form. Here's what our template will look like:

code/first-app/angular-reddit/src/app/app.component.html

```
<form class="ui large form segment">
  <h3 class="ui header">Add a Link</h3>

  <div class="field">
    <label for="title">Title:</label>
    <input name="title" id="title" #newtitle> <!-- changed -->
  </div>
  <div class="field">
    <label for="link">Link:</label>
    <input name="link" id="link" #newlink> <!-- changed -->
  </div>

  <!-- added this button -->
  <button (click)="addArticle(newtitle, newlink)"
```