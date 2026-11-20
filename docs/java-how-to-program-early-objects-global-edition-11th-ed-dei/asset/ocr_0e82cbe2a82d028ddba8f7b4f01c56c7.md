```
// create new thread pool
ExecutorService executorService = Executors.newCachedThreadPool();

// create BlockingBuffer to store ints
Buffer sharedLocation = new BlockingBuffer();

executorService.execute(new Producer(sharedLocation));
executorService.execute(new Consumer(sharedLocation));

executorService.shutdown();
executorService.awaitTermination(1, TimeUnit.MINUTES);
}
```

```
Producer writes 1    Buffer cells occupied: 1
Consumer reads 1     Buffer cells occupied: 0
Producer writes 2    Buffer cells occupied: 1
Consumer reads 2     Buffer cells occupied: 0
Producer writes 3    Buffer cells occupied: 1
Consumer reads 3     Buffer cells occupied: 0
Producer writes 4    Buffer cells occupied: 1
Consumer reads 4     Buffer cells occupied: 0
Producer writes 5    Buffer cells occupied: 1
Consumer reads 5     Buffer cells occupied: 0
Producer writes 6    Buffer cells occupied: 1
Consumer reads 6     Buffer cells occupied: 0
Producer writes 7    Buffer cells occupied: 1
Consumer reads 7     Buffer cells occupied: 0
Producer writes 8    Buffer cells occupied: 1
Consumer reads 8     Buffer cells occupied: 0
Producer writes 9    Buffer cells occupied: 1
Consumer reads 9     Buffer cells occupied: 0
Producer writes 10   Buffer cells occupied: 1

Producer done producing
Terminating Producer
Consumer reads 10    Buffer cells occupied: 0
Consumer read values totaling 55
Terminating Consumer
```

Fig. 23.15 Two threads manipulating a blocking buffer that properly implements the producer/consumer relationship. (Part 2 of 2.)

While methods put and take of ArrayBlockingQueue are properly synchronized, BlockingBuffer methods blockingPut and blockingGet (Fig. 23.14) are not declared to be synchronized. Thus, the statements performed in method blockingPut—the put operation (Fig. 23.14, line 15) and the output (lines 16–17)—are not atomic; nor are the statements in method blockingGet—the take operation (line 23) and the output (lines 24–25). So there’s no guarantee that each output will occur immediately after the corresponding put or take operation, and the outputs may appear out of order. Even if they do, the ArrayBlockingQueue object properly synchronizing access to the data, as evidenced by the fact that the sum of values read by the consumer is always correct.