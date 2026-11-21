```
16 newMessages: Subject<Message> = new Subject<Message>();
17
18 // 'messages' is a stream that emits an array of the most up to date messages
19 messages: Observable<Message[]>;
20
21 // 'updates' receives operations_to be applied to our 'messages'
22 // it's a way we can perform changes on *all* messages (that are currently
23 // stored in 'messages')
24 updates: Subject<any> = new Subject<any>();
25
26 // action streams
27 create: Subject<Message> = new Subject<Message>();
28 markThreadAsRead: Subject<any> = new Subject<any>();
29
30 constructor() {
31 this.messages = this.updates
32 // watch the updates and accumulate operations on the messages
33 .scan((messages: Message[],
34 operation: IMessagesOperation) => {
35 return operation(messages);
36 },
37 initialMessages)
38
39 // make sure we can share the most recent list of messages across anyone
40 // who's interested in subscribing and cache the last known list of
41 // messages
42 .publishReplay(1)
43 .refCount();
44
45 // 'create' takes a Message and then puts an operation (the inner function)
46 // on the 'updates' stream to add the Message to the list of messages.
47 //
48 // That is, for each item that gets added to 'create' (by using 'next')
49 // this stream emits a concat operation function.
50 //
51 // Next we subscribe 'this.updates' to listen to this stream, which means
52 // that it will receive each operation that is created
53 //
54 // Note that it would be perfectly acceptable to simply modify the
55 // "addMessage" function below to simply add the inner operation function to
56 // the update stream directly and get rid of this extra action stream
57 // entirely. The pros are that it is potentially clearer. The cons are that
58 // the stream is no longer composable.
59 this.create
60 .map(function(message: Message): IMessagesOperation {
```