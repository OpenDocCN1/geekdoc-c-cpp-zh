# # Introduction to Redux with TypeScript

In this chapter and the next we'll be looking at a data-architecture pattern called Redux. In this chapter we're going to discuss the ideas behind Redux, build our own mini version, and then hook it up to Angular. In the next chapter we'll use Redux to build a bigger application.

In most of our projects so far, we've managed state in a fairly direct way: We tend to grab data from services and render them in components, passing values down the component tree along the way.

Managing our apps in this way works fine for smaller apps, but as our apps grow, having multiple components manage different parts of the state becomes cumbersome. For instance, passing all of our values down our component tree suffers from the following downsides:

**Intermediate property passing** - In order to get state to any component we have to pass the values down through `inputs`. This means we have many intermediate components passing state that it isn't directly using or concerned about

**Inflexible refactoring** - Because we're passing `inputs` down through the component tree, we are introducing a coupling between parent and child components that often isn't necessary. This makes it more difficult to put a child component somewhere else in the hierarchy because we have to change all of the new parents to pass the state

**State tree and DOM tree don't match** - The “shape” of our state often doesn't match the “shape” of our view/component hierarchy. By passing all data through the component tree via `props` we run into difficulties when we need to reference data in a far branch of the tree

**State throughout our app** - If we manage state via components, it's difficult to get a snapshot of the total state of our app. This can make it hard to know which