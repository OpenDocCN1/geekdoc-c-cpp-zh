![](bbox=[0.11, 0.12, 0.59, 0.23])

For that, let's use the `ng` tool to generate a new component:

```
ng generate component.article
```

We have three parts to defining this new component:

+   1. Define the ArticleComponent view in the template
+   2. Define the ArticleComponent properties by annotating the class with @Component
+   3. Define a component-definition class (ArticleComponent) which houses our component logic

Let's talk through each part in detail:

# Creating the ArticleComponent template

We define the template using the file article.component.html:

```
code/first-app/angular-reddit/src/app/article/article.component.html

1 <div class="four wide column center aligned votes">
2 <div class="ui statistic">
3 <div class="value">
4 [{ votes }]
5 </div>
6 <div class="label">
7 Points
8 </div>
9 </div>
10 </div>
11 <div class="twelve wide column">
12 <a class="ui large header" href="[{ link }]">
```