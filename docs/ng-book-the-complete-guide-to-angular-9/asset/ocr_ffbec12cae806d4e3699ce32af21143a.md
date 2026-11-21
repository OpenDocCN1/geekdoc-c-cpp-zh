Finally, let's write the methods that will help us change things on our component, to trigger our DoCheck hook:

```
code/advanced-components/src/app/lifecycle/differs/comment.component.ts

63 remove(): void {
64   this.onRemove.emit(this.comment);
65 }
66
67 clear(): void {
68   delete this.comment.comment;
69 }
70
71 like(): void {
72   this.comment.likes += 1;
73 }
```

The remove() method will emit the event indicating that the user asked for this comment to be removed, the clear() method will remove the comment text from the comment object, and the like() method will increase the like counter for the comment.

# Rendering a list of comments with CommentsListComponent

Now that we have written a component for one individual comment, let's write a second component that will be responsible for rendering the list of comments. First the template:

```
code/advanced-components/src/app/lifecycle/differs/comments-list.component.html

1 <app-comment
2   *ngFor="let comment of comments"
3   [comment]="comment"
4   (onRemove)="removeComment($event)">
5 </app-comment>
6
7 <button
8   class="ui primary button"
9   (click)="addComment()">
10 Add
11 </button>
```