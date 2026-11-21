```
code/rxjs/rxjs-chat/src/app/chat-window/chat-window.component.ts
1 import {
2 Component,
3 Inject,
4 ElementRef,
5 OnInit,
6 ChangeDetectionStrategy
7 } from '@angular/core';
8 import { Observable } from 'rxjs';
9
10 import { User } from './../user/user.model';
11 import { UsersService } from './../users/users.service';
12 import { Thread } from './../thread/thread.model';
13 import { ThreadService } from './../thread/thread.service';
14 import { Message } from './../message/message.model';
15 import { MessagesService } from './../message/messages.service';
16
17 @Component({
18 selector: 'chat-window',
19 templateUrl: './chat-window.component.html',
20 styleUrls: ['./chat-window.component.css'],
21 changeDetection: ChangeDetectionStrategy.OnPush
22 })
23 export class ChatWindowComponent implements OnInit {
24 messages: Observable<any>;
25 currentThread: Thread;
26 draftMessage: Message;
27 currentUser: User;
28
29 constructor(public messagesService: MessagesService,
30 public threadsService: ThreadService,
31 public usersService: UsersService,
32 public el: ElementRef {
33 }
34
35 ngOnInit(): void {
36 this.messages = this.threadsService.currentThreadMessages;
37
38 this.draftMessage = new Message();
39
40 this.threadsService.currentThread.subscribe(
41 (thread: Thread) => {
42 this.currentThread = thread;
43 });
```