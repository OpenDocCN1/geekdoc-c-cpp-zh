```
code/first-app/angular-reddit/src/app/app.component.ts
constructor() {
  this.articles = [
    new Article('Angular', 'http://angular.io', 3),
    new Article('Fullstack', 'http://fullstack.io', 2),
    new Article('Angular Homepage', 'http://angular.io', 1),
  ];
}
```

# Configuring the ArticleComponent with inputs

Now that we have a list of Article models, how can we pass them to our ArticleComponent component?

Here again we use Inputs. Previously we had our ArticleComponent class defined like this:

```
code/first-app/angular-reddit/src/app/article/article.component.ts
export class ArticleComponent implements OnInit {
  @HostBinding('attr.class') cssClass = 'row';
  article: Article;
  constructor() {
    this.article = new Article(
      'Angular',
      'http://angular.io',
      10);
  }
}
```

The problem here is that we've hard coded a particular Article in the constructor. The point of making components is not only encapsulation, but also reusability.

What we would really like to do is to configure the Article we want to display. If, for instance, we had two articles, article1 and article2, we would like to be able to reuse the app-article component by passing an Article as a "parameter" to the component like this: