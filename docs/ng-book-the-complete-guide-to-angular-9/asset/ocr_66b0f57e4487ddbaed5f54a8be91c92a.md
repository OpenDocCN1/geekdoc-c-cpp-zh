```
// We want to mark the current thread as selected,
// so we store the currentThreadId as a value
this.currentThreadId = getCurrentThread(state).id;
}
handleThreadClicked(thread: Thread) {
  this.store.dispatch(ThreadActions.selectThread(thread));
}
}
```

We're storing two instance variables on this component:

+   - threads - the list of Threads
+   - currentThreadId - the current thread (conversation) that the user is participating in

In our constructor we keep a reference to the Redux store and subscribe to updates. When the store changes, we call updateState(). updateState() keeps our instance variables in sync with the Redux store. Notice that we're using two selectors:

+   - getAllThreads and
+   - getCurrentThread

which keep their respective instance variables up to date.

The one new idea we've added is an event handler: handleThreadClicked. handleThreadClicked will dispatch the selectThread action. The idea here is that when a thread is clicked on, we'll tell our store to set this new thread as the selected thread and the rest of the application should update in turn.

# ChatThreadsComponent template

Let's look at the ChatThreadsComponent template and its configuration: