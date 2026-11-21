```
code/first-app/angular-hello-world/src/app/user-item/user-item.component.html
<p>
Hello {{ name }}
</p>
```

On the template notice that we added a new syntax: {{ name }}. The brackets are called template tags (or sometimes mustache tags).

Whatever is between the template tags will be expanded as an expression. Here, because the template is bound to our Component, the name will expand to the value of this.name i.e. 'Felipe'.

# Try It Out

After making these changes reload the page and the page should display Hello Felipe