```
code/built-in-directives/src/app/ng-for-example/ng-for-example.component.html

<h4 class="ui horizontal divider header">
  Simple list of strings
</h4>

<div class="ui list" *ngFor="let c of cities">
  <div class="item">{{ c }}</div>
</div>
```

And it will render each city inside the div as you would expect:

Simple list of strings

Miami

Sao Paulo

New York

# Result of the ngFor directive usage

We can also iterate through an array of objects like these:

```
code/built-in-directives/src/app/ng-for-example/ng-for-example.component.ts

this.people = [
  { name: "Anderson", age: 35, city: 'Sao Paulo' },
  { name: 'John', age: 12, city: 'Miami' },
  { name: 'Peter', age: 22, city: 'New York' }
];
```

And then render a table based on each row of data: