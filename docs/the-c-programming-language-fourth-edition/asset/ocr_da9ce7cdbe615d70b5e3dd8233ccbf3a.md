```
1241
using PTT = Res(Args);
Sync_queue<packaged_task<PTT>> server;
Res f(Args);
// function: do something
struct G {
Res operator()(Args);
// function object: do something
// ...
};
auto h = [=](Args a) {/* do something */ };
// lambda
packaged_task<PTT> job1(f);
packaged_task<PTT> job2(G{});
packaged_task<PTT> job3(h);
auto f1 = job1.get_future();
auto f2 = job2.get_future();
auto f3 = job3.get_future();
server.put(move(job1));
server.put(move(job2));
```