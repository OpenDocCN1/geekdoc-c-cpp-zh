```
6  A Simulate the first
7      network stream
8  auto stream1 = sender(std::move(fakeBytes1));
9
10 B Create the Parse coroutine and store the handle in p
11 auto p = Parse();
12
13 ProcessStream(stream1, p); C Process the bytes
14
15 D Simulate the reopening of the network stream
16     std::vector<byte> fakeBytes2{
17         'W', 'B', 'o', '_B', 'r', '_B', '1_B', '_d_B, ESC, SOF, 0x99_B};
18
19 E Simulate a second network stream
20 auto stream2 = sender(std::move(fakeBytes2));
21
22 F We still use the former p and feed it with new bytes
23 ProcessStream(stream2, p);
```

With A we create the sender and pass the first bytes to it as a std::vector. This creates the first coroutine, which we store in stream1. Next, in B, we create the Parse coroutine and save the handle to Parse’s generator in p. We pass stream1 and p to ProcessStream for processing. This is the simulation of the first part of the network byte-stream. Let’s suppose that, at this point, the connection gets terminated.

In D, we reopen the stream by passing the second part of bytes to sender and store the coroutine in stream2 as E shows. The interesting part now is F. We can reuse p our Parse coroutine. The coroutine still has the former state preserved and is able to continue where the coroutine was left before the simulated stream was disrupted. If you look closely, you can see that the disruption occurred, in fact, at a point where p already saw ESC + SOF and, with that, was in a frame.