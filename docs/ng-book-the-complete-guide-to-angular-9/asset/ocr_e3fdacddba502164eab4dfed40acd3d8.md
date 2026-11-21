Notice that the structure of this import is of the format import { things } from wherever. In the { things } part what we are doing is called destructuring. Destructuring is a feature provided by ES6 and TypeScript. We will talk more about it in the next chapter.

The idea with import is a lot like import in Java or require in Ruby: we’re pulling in these dependencies from another module and making these dependencies available for use in this file.

# Component Decorators

After importing our dependencies, we are declaring the component:

```
code/first-app/angular-hello-world/src/app/hello-world/hello-world.component.ts

@Component({
  selector: 'app-hello-world',
  templateUrl: './hello-world.component.html',
  styleUrls: ['./hello-world.component.css']
})
```

If you’re new to TypeScript then the syntax of this next statement might seem a little foreign:

```
@Component({
  // ...
})
```

What is going on here? These are called decorators.

We can think of decorators as metadata added to our code. When we use @Component on the HelloWorld class, we are “decorating” HelloWorld as a Component.

We want to be able to use this component in our markup by using a <app-hello-world> tag. To do that, we configure the @Component and specify the selector as app-hello-world.