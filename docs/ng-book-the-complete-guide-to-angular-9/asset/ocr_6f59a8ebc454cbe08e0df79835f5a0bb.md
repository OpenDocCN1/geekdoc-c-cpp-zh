# # Implementing UsersService

The point of the UsersService is to provide a place where our application can learn about the current user and also notify the rest of the application if the current user changes.

The first thing we need to do is create a TypeScript class and add the @Injectable decorator.

```
code:rxjs/rxjs-chat/src/app/user/users.service.ts

export class UsersService {
  // 'currentUser' contains the current user
  currentUser: Subject<User> = new BehaviorSubject<User>(null);

  public setCurrentUser(newUser: User): void {
    this.currentUser.next(newUser);
  }
}
```

![](bbox=[0.121, 0.519, 0.18, 0.574])

We make a class that we will be able to use as a dependency to other components in our application. Briefly, two benefits of dependency-injection are:

+   1. we let Angular handle the lifecycle of the object and
+   2. it's easier to test injected components.

We talk more about @Injectable in the chapter on dependency injection, but the result is that we can now inject other dependencies into our constructor like so:

```
class UsersService {
  constructor(public someOtherService: SomeOtherService) {
    // do something with 'someOtherService' here
  }
}
```