# # Using Real Redux

Now that we’ve built our own mini-redux you might be asking, “What do I need to do to use the real Redux?” Thankfully, not very much. Let’s update our code to use the real Redux now!

> > If you haven't already, you'll want to run npm install in the code/redux/redux-chat/tutorial directory.

The first thing we need to do is import Action, Reducer, and Store from the redux package. We’re also going to import a helper method createStore while we’re at it:

```
```ts
// code/redux/redux-chat/tutorial/09-real-redux.ts
import {
  Action,
  Reducer,
  Store,
  createStore
} from 'redux';
```
```

Next, instead of specifying our initial state when we create the store instead we’re going to let the reducer create the initial state. Here we’ll do this as the default argument to the reducer. This way if there is no state passed in (e.g. the first time it is called at initialization) we will use the initial state:

```
```ts
// code/redux/redux-chat/tutorial/09-real-redux.ts
let initialState: AppState = { messages: [] };
let reducer: Reducer<AppState> =
  (state: AppState = initialState, action: Action) => {
```
```

What’s neat about this is that the rest of our reducer stays the same!

The last thing we need to do is create the store using the createStore helper method from Redux: