# The UsersState

Our UsersState holds a reference to the currentUser.

```
code/redux/redux-chat/src/app/user/users.reducer.ts

export interface UsersState {
  currentUser: User;
}

const initialState: UsersState = {
  currentUser: null
};
```

You could imagine that this branch of the state tree could hold information about all of the users, when they were last seen, their idle time, etc. But for now this will suffice.

We'll use initialState in our reducer when we define it below, but for now we're just going to set the current user to null.

# The ThreadsState

Let's look at the ThreadsState:

```
code/redux/redux-chat/src/app/thread/threads.reducer.ts

export interface ThreadsEntities {
  [id: string]: Thread;
}

export interface ThreadsState {
  ids: string[];
  entities: ThreadsEntities;
  currentThreadId?: string;
}

const initialState: ThreadsState = {
  ids: [],
  currentThreadId: null,
  entities: {}
};
```