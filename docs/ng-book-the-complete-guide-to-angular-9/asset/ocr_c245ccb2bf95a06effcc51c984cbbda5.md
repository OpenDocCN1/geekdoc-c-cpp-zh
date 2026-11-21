```
code/advanced-components/src/app/lifecycle/differs/comments-list.component.ts

removeComment(comment) {
    const pos = this.comments.indexOf(comment);
    this.comments.splice(pos, 1);
}
```

And finally we declare our change detection method ngDoCheck():

```
code/advanced-components/src/app/lifecycle/differs/comments-list.component.ts

ngDoCheck(): void {
    const changes = this.differ.diff(this.comments);
    if (changes) {
        changes.forEachAddedItem(r => console.log('Added', r.item));
        changes.forEachRemovedItem(r => console.log('Removed', r.item));
    }
}
```

The iterable differ behaves the same way as the key-value differ but it only provides methods for items that were added or removed.

When we run the app now, we get the list of comments with one comment: