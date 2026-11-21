# code/first-app/angular-reddit/src/app/article/article.component.ts

```
export class ArticleComponent implements OnInit {
  #HostBinding('attr.class') cssClass = 'row';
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

+   1. cssClass - the CSS class we want to apply to the "host" of this component
+   2. votes - a number representing the sum of all upvotes, minus the downvotes
+   3. title - a string holding the title of the article
+   4. link - a string holding the URL of the article

We want each app-article to be on its own row. We're using Semantic UI, and Semantic provides a CSS class for rows²² called row.

In Angular, a component host is the element this component is attached to. We can set properties on the host element by using the @HostBinding() decorator. In this

*http://semantic-ui.com/collections/grid.html