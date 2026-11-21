Here is where we specify our @Input()s of thread and selected, as well as the @Output() of onThreadSelected.

# # ChatThreadComponent template

Here's the code for our @Component decorator and template:

```
code/redux/redux-chat/src/app/chat-thread/chat-thread.component.html
<div class="media conversation">
  <div class="pull-left">
    <img class="media-object avatar"
         src="{{thread.avatarSrc}}">
  </div>
  <div class="media-body">
    <h5 class="media-heading contact-name">{{thread.name}}
      <span *ngIf="selected">&bull;</span>
    </h5>
    <small class="message-preview">
      {{ thread_messages[thread_messages.length - 1].text }}
    </small>
  </div>
  <a (click)="clicked($event)" class="div-link">Select</a>
</div>
```

Notice that in our view we've got some straight-forward bindings like {{thread.avatarSrc}}, {{thread.name}}. In the message-preview tag we've got the following:

```
{{ thread_messages[thread_messages.length - 1].text }}
```

This gets the last message in the thread and displays the text of that message. The idea is we are showing a preview of the most recent message in that thread.

We've got an *ngIf which will show the &bull; symbol only if this is the selected thread.

Lastly, we're binding to the (click) event to call our clicked() handler. Notice that when we call clicked we're passing the argument $event. This is a special variable provided by Angular that describes the event. We use that in our clicked handler by calling event.preventDefault(). This makes sure that we don't navigate to a different page.