Each message has:

+   - id - the id of the message
+   - sentAt - when the message was sent
+   - isRead - a boolean indicating that the message was read
+   - author - the User who wrote this message
+   - text - the text of the message
+   - thread - a reference to the containing Thread

# App State

Now that we have our models, let's talk about the shape of our central state. In the previous chapter, our central state was a single object with the key counter which had the value of a number. This app, however, is more complicated.

Here's the first part of our app state:

```
code/redux/redux-chat/src/app/app.reducer.ts

export interface AppState {
  users: UsersState;
  threads: ThreadsState;
}
```

Our AppState is also an interface and it has two top level keys: users and threads - these are defined by two more interfaces UsersState and ThreadsState, which are defined in their respective reducers.

# A Word on Code Layout

This is a common pattern we use in Redux apps: the top level state has a top-level key for each reducer. In our app we're going to keep this top-level reducer in app.reducer.ts.

Each reducer will have it's own file. In that file we'll store:

+   - The interface that describes that branch of the state tree