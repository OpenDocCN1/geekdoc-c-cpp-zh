# # Adding a New Thread Action Creators

Here's the action creator for adding a new Thread to our state:

```
code/redux/redux-chat/src/app/thread/thread.actions.ts
22 export const ADD_THREAD = '[Thread] Add';
23 export interface AddThreadAction extends Action {
24   thread: Thread;
25 }
26 export const addThread: ActionCreator<AddThreadAction> =
27   (thread) => ({
28     type: ADD_THREAD,
29     thread: thread
30   });
```

Notice that this is structurally very similar to our previous action creator. We define a const `ADD_THREAD` that we can switch on, a custom `Action`, and an action creator `addThread` which generates the Action.

Notice that we don't initialize the `Thread` itself here - the `Thread` is accepted as an argument.

# # Adding a New Thread Reducer

Now let's start our ThreadsReducer by handling `ADD_THREAD`:

```
code/redux/redux-chat/src/app/thread/threads.reducer.ts
45 export const ThreadsReducer =
46   function(state: ThreadsState = initialState, action: Action): ThreadsState {
47   switch (action.type) {
48   // Adds a new Thread to the list of entities
49   case ThreadActions.ADD_THREAD: {
50     const thread = (<ThreadActions.AddThreadAction>action).thread;
51     if (state.ids.includes(thread.id)) {
52       return state;
53     }
54     return {
55   }
```