```
ids: [ ...state.ids, thread.id ],
currentThreadId: state.currentThreadId,
entities: Object.assign({}, state.entities, {
  [thread.id]: thread
});
};
}
// Adds a new Message to a particular Thread
```

Our ThreadsReducer handles the ThreadsState. When we handle the ADD_THREAD action, we cast the action object back into a ThreadActions.AddThreadAction and then pull the Thread out.

Next we check to see if this new thread.id already appears in the list of state.ids. If it does, then we don't make any changes, but instead return the current state.

However if this thread is new, then we need to add it to our current state.

Remember when we create a new ThreadsState we need to take care not to mutate our old state. This looks more complicated than any state we've done so far, but it's not very different in principle.

We start by adding our thread.id to the ids array. Here we're using the ES6 spread operator (...) to indicate that we want to put all of the existing state.ids into this new array and then append thread.id to the end.

currentThreadId does not change when we add a new thread, so we return the old state.currentThreadId for this field.

For entities, remember that it is an object where the key is the string id of each thread and the value is the thread itself. We're using Object.assign here to create a new object that merges the old state.entities with our newly added thread into a new object.