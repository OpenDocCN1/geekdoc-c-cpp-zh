![](bbox=[0.3, 0.1, 0.75, 0.21])

After incorporating the event handler function in Listing 9.3, run the code. When the page is loaded, select the second thumbnail and then select the third thumbnail. This performs a pushState for each, adding them to the history entry list. By adding the previous popstate event handler, whenever the user clicks the back or forward button in the browser, you catch the event and can then load the right image for the user based on the stored state on the event.

Now click the back button in the browser. The popstate event handler will be called. You will first retrieve the state by assigning the event state to the current image and then use this to display the correct image and set the title. For verification, you will then update the stateInfo div so you can see what was popped in the history (see Figure 9.2).

Note that the event is triggered even by selecting one of the entries from the history drop-down in your browser. Play around with the code to see how the pushState and popstate events handle the history traversal.

> > Tip
> >
> > A user can navigate back in the history of the browser any number of steps via the history menu or the history API commands such as go and back in scripting. It is best to tie in the data element of the history entry to a key that lets you know exactly what the context of the entry is. For example, this could be a unique number to an item, a slide number, or some other unique index. In this way, when the popstate event is handled, the code will know exactly which element to work with instead of just the last one visited.

# ## BEGINNER RECIPE: Changing History with replaceState

The replaceState method of the History API is used to replace the current entry in the browser history with a new entry. The parameters are the same as pushState: data, title, and an optional URL field. The replaceState method is beneficial for updating the state of a history entry as the context changes or setting the initial state of a page. The replaceState method takes the following form:

```
history.replaceState(data, title [,url])
```

When a page is loaded fresh in a browser, the title and URL are stored in the history entry. However, no context data is stored along with this information. To store