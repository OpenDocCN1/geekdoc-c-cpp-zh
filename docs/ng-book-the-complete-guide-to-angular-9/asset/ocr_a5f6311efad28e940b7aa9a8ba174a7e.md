```
Submit link
</button>
</form>

<!- - start adding here - ->
<div class="ui grid posts">
  <app-article
    *ngFor="let article of articles"
    [article]="article">
  </app-article>
</div>
<!- - end adding here - ->
```

Remember when we rendered a list of names as a bullet list using the ngFor directive earlier in the chapter? This syntax also works for rendering multiple components.

The *ngFor="let article of articles" syntax will iterate through the list of articles and create the local variable article (for each item in the list).

To specify the article input on a component, we are using the [inputName]="inputValue" expression. In this case, we're saying that we want to set the article input to the value of the local variable article set by ngFor.

![](bbox=[0.1, 0.53, 0.15, 0.59])

We are using the variable article many times in that previous code snippet, it's (potentially) clearer if we rename the temporary variable created by ngFor to foobar:

```
1 <app-article
2   *ngFor="let foobar of articles"
3   [article]="foobar">
4 </app-article>
```

So here we have three variables:

+   1. articles which is an Array of Articles, defined on the AppComponent
+   2. foobar which is a single element of articles (an Article), defined by ngFor
+   3. article which is the name of the field defined on inputs of the ArticleComponent.

Basically, ngFor generates a temporary variable foobar and then we're passing it in to app-article