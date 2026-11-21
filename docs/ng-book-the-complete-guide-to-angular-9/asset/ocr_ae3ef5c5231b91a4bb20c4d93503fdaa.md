# currentUser stream

Next we setup a stream which we will use to manage our current user:

```
code/rxjs/rxjs-chat/src/app/user/users.service.ts
12 currentUser: Subject<User> = new BehaviorSubject<User>(null);
```

There's a lot going on here, so let's break it down:

+   - We're defining an instance variable currentUser which is a Subject stream.
+   - Concretely, currentUser is a BehaviorSubject which will contain User.
+   - However, the first value of this stream is null (the constructor argument).

If you haven't worked with RxJS much, then you may not know what Subject or BehaviorSubject are. You can think of a Subject as a “read/write” stream.

> Technically a Subject^81 inherits from both Observable^82 and Observer^83

One consequence of streams is that, because messages are published immediately, a new subscriber risks missing the latest value of the stream. BehaviourSubject compensates for this.

BehaviorSubject^84 has a special property in that it stores the last value. Meaning that any subscriber to the stream will receive the latest value. This is great for us because it means that any part of our application can subscribe to the UsersService.currentUser stream and immediately know who the current user is.

# Setting a new user

We need a way to publish a new user to the stream whenever the current user changes (e.g. logging in).

There’re two ways we can expose an API for doing this:

+   *81 https://github.com/Reactive-Extensions/RxJS/blob/master/doc/api/subjects/subject.md
+   *82 https://github.com/Reactive-Extensions/RxJS/blob/master/doc/api/core/observable.md
+   *83 https://github.com/Reactive-Extensions/RxJS/blob/master/doc/api/core/observer.md
+   *84 https://github.com/Reactive-Extensions/RxJS/blob/master/doc/api/subjects/behaviorsubject.md