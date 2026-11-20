# # Promises and Futures

+   - promise and future together form *one-time* communication channel for passing result (i.e., value or exception) of computation from one thread to same or another thread

+   - **promise**: object associated with promised result (i.e., value or exception) to be produced

+   - **future**: object through which promised result later made available

+   - **shared state**: holds promised result for access through future object (shared by promise object and corresponding future object)

+   - producer of result uses promise object to store result in shared state

+   - consumer uses future object (corresponding to promise) to retrieve result from shared state

![](bbox=[0.35, 0.66, 0.65, 0.92])