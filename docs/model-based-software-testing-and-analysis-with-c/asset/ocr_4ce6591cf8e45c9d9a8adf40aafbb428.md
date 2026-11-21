```
namespace SPImpl
{
public enum Status { Cancelled, Completed }
public delegate void ResponseEventDelegate(string cmd, int id,
    int credits, Status s);

public class Server
{
    Random rnd = new Random();
    int activeRequests = 0;
    public event ResponseEventDelegate ResponseEvent;

    public bool IsBusy { get { return activeRequests > 0; } }

    public void Request(string cmd, int id, int credits)
    {
        activeRequests += 1;
        new Thread(Reg).Start(new IComparable[] { cmd, id, credits });
    }

    void Req(object data)
    {
        IComparable[] args = (IComparable[])data;
        Thread.Sleep(rnd.Next(100));
        if (ResponseEvent != null)
            ResponseEvent((string)args[0], (int)args[1],
                rnd.Next((int)args[2]), Status.Completed);
        activeRequests -= 1;
    }
}
}
```

Figure 16.4. Mock implementation of an SP server.

them in the observation queue of the conformance tester. The only controllable actions that the stepper recognizes are setup and work actions. The stepper maps a request action to actual request data and calls the server to process the request.

# 16.4 Partial explorability

Recall that a model program is explorable if all the parameters of all the actions have finite domains in all states. This condition is needed in order to explore the state space of a model program and to visualize it using mcv for example. The