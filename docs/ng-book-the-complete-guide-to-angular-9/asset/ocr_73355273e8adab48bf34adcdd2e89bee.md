```
code/first-app/angular-reddit/src/app/app.component.ts

20   addArticle(title: HTMLInputElement, link: HTMLInputElement): boolean {
21     console.log('Adding article title: ' + $(title).value() and link: $(link).value());
22     this.articles.push(new Article(title.value, link.value, 0));
23     title.value = '';
24     link.value = '';
25     return false;
26   }
```

This will:

+   1. create a new Article instance with the submitted title and URL
+   2. add it to the array of Articles and
+   3. clear the input field values

> How are we clearing the input field values? Well, if you recall, title and link are HTMLInputElement objects. That means we can set their properties. When we change the value property, the input tag on our page changes.

After adding a new article in our input fields and clicking the Submit Link we will see the new article added!

# Finishing Touches

# Displaying the Article Domain

As a nice touch, let's add a hint next to the link that shows the domain where the user will be redirected to when the link is clicked.

Let's add a domain method to the Article class: