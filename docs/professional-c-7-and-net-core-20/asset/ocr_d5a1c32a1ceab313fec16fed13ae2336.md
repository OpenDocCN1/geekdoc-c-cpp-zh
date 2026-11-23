The method WriterMethod tries to acquire a write lock to change all values of the collection. In the Main method, six tasks are started that invoke either the method ReaderMethod or the method WriterMethod (code file ReaderWriterLockSample/Program.cs):

```
class Program
{
    private static List<int> _items = new List<int>() { 0, 1, 2, 3, 4, 5 };
    private static ReaderWriterLockSlim _rwl =
        new ReaderWriterLockSlim(LockRecursionPolicy.SupportsRecursion);

    public static void ReaderMethod(object reader)
    {
        try
        {
            _rwl.EnterReadLock();
            for (int i = 0; i < _items.Count; i++)
            {
                Console.WriteLine($"Reader {reader}, loop: {i}, item: {_items[i]}");
                Task.Delay(40).Wait();
            }
        }
        finally
        {
            _rwl.ExitReadLock();
        }
    }

    public static void WriterMethod(object writer)
    {
        try
        {
            while (!_rwl.TryEnterWriteLock(50))
            {
                Console.WriteLine($"Writer {writer} waiting for the write lock*");
                Console.WriteLine($"Current reader count: {_rwl.CurrentReadCount}*");
            }
            Console.WriteLine($"Writer {writer} acquired the lock*");
            for (int i = 0; i < _items.Count; i++)
            {
                _items[i]++;
                Task.Delay(50).Wait();
            }
            Console.WriteLine($"Writer {writer} finished*");
        }
        finally
        {
            _rwl.ExitWriteLock();
        }
    }

    static void Main()
    {
        var taskFactory = new TaskFactory(TaskCreationOptions.LongRunning,
            TaskContinuationOptions.None);
        var tasks = new Task[6];
        tasks[0] = TaskFactory.StartNew(ReaderMethod, 1);
        tasks[1] = TaskFactory.StartNew(ReaderMethod, 1);
        tasks[2] = TaskFactory.StartNew(WriterMethod, 2);
        tasks[3] = TaskFactory.StartNew(ReaderMethod, 3);
        tasks[4] = TaskFactory.StartNew(ReaderMethod, 3);
        tasks[5] = TaskFactory.StartNew(ReaderMethod, 4);
        Task.WaitAll(tasks);
    }
}
```