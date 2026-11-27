```
receive
    {Pid, "casa"} ->
        Pid ! "house",
        loop();
    ...
```

We match any element (this should always be a process ID), followed by the word casa. We then send the word house to the receiver and loop back to the top.

Note the pattern match. This is a common form for a receive, where the ID of the sending process is the first element of a tuple. Otherwise, the only major difference is sending the result rather than printing it. Sending a message gets a little more complicated, though.

# Sending Synchronously

The other side of the equation needs to send a message and then immediately wait for a response. Given a process ID in Receiver, sending a synchronous message will look something like this:

```
Receiver ! "message_to_translate",
    receive
        Message -> do_something_with(Message)
    end
```

Since we'll be sending messages so often, we'll simplify the service by encapsulating a request to the server. In our case, that simple remote procedure call looks like this:

```
translate(To, Word) ->
    To ! {self(), Word},
    receive
        Translation -> Translation
    end
```

When you put it all together, you get a concurrent program that's only marginally more complicated.

```
Download erlang/translate_service.erl
-module(translate_service).
-export([loop/0, translate/2]).
loop() ->
```

```
receive
    {From, "casa"} ->
        From ! "house",
        loop();
```