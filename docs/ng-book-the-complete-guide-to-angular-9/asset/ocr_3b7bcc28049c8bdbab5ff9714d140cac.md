```
constructor(public threadsService: ThreadsService) {
}

ngOnInit(): void {
    this.threadsService.currentThread
        .subscribe((currentThread: Thread) => {
            this.selected = currentThread &&
                this.thread &&
                (currentThread.id === this.thread.id);
        });
}

clicked(event: any): void {
    this.threadsService.setCurrentThread(this.thread);
    event.preventDefault();
}
```

We'll come back and look at the template in a minute, but first let's look at the component definition controller.

# ChatThreadComponent Controller and ngOnInit

Notice that we're implementing a new interface here: OnInit. Angular components can declare that they listen for certain lifecycle events. We talk more about lifecycle events here in the Advanced Components chapter.

In this case, because we declared that we implement OnInit, the method ngOnInit will be called on our component after the component has been checked for changes the first time.

A key reason we will use ngOnInit is because our thread property won't be available in the constructor.

Above you can see that in ngOnInit we subscribe to threadsService.currentThread and if the currentThread matches the thread property of this component, we set selected to true (conversely, if the Thread doesn't match, we set selected to false).

We also setup an event handler clicked. This is how we handle selecting the current thread. In our template (below), we will bind clicked() to clicking on the thread view. If we receive clicked() then we will tell the threadsService we want to set the current thread to the Thread of this component.