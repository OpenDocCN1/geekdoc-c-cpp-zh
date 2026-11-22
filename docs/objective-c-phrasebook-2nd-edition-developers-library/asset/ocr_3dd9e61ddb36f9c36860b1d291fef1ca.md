objects, which we'll look at towards the end of this chapter, then you can use this as the name of the object that you are serving, and ignore the DNS-related underpinnings of the Bonjour system. For often things, the port that you publish is often more useful and the name will be something that you will present to users.

You search for peers using the NSNetServiceBrowser class. This is a little bit more tricky to use correctly. Publishing services is synchronous; you send a -publish message to your NSNetService instance and the service is published. Searching is asynchronous and requires a run loop to be active.

When you send the search message to the browser, it will transmit a DNS request. It may take a while to get the response back and you probably don't want to stop the user from doing anything while you search, so this method returns immediately.

When it receives a response, this class will send a message to its delegate with a new NSNetService instance describing each server that it finds. It will then keep listening until you send it a -stop message.

In a lot of cases, you will never send this message. You can just leave the browser running in the background for the lifetime of your process and get notifications whenever a new peer pops up on the local network. You can then trigger an update in your user interface showing