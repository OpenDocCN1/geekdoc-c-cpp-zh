
them, makes a cigarette, and smokes it for a random amount of time. Upon finishing
his cigarette, he signals the agent who then repeats the cycle.

It should be stressed that the problem definition used here is far more challenging
than the typical setup described in the literature. In the literature, the agent signals
the appropriate smoker to start making a cigarette. Here it is the smokers who must
decide who should continue.

The solution is shown in Listing 3.30:

**Listing 3.30: A monitor-based solution to the cigarette smokers problem.**

```cpp
1 // File : smokers.cpp
2
3 #define TOBACCO_PAPER 0
4 #define TOBACCO_MATCHES 1
5 #define PAPER_MATCHES 2
6 #define MAXSLEEP 1000
7
8 const char *msg[]={"having matches", "having paper", "having tobacco"};
9
10 //************************************************************
11 class Monitor
12 {
13 private:
14 mutex l;
15 condition_variable w, finish;
16 int newIngred;
17 int exit;
18 public:
19 Monitor();
20 // return 0 if OK. Otherwise it means termination
21 int canSmoke(int);
22 void newIngredient(int);
23 void finishedSmoking();
24 void finishSim();
25 };
26
27 Monitor::Monitor(): newIngred(-1), exit(0) {}
28
29 void Monitor::newIngredient(int newi)
30 {
31 unique_lock< mutex > ul(l);
32 newIngred = newi;
33 w.notify_all();
34 finish.wait(ul); // wait for smoker to finish
35 }
36
37 int Monitor::canSmoke(int missing)
38 {
39 unique_lock< mutex > ul(l);
40 while(newIngred != missing && !exit)
41 w.wait(ul);
42 return exit;
43 }
44
45 void Monitor::finishedSmoking()
46 {
47     lock_guard< mutex > lg(l);
48     newIngred = -1;
49     finish.notify_one();
50 }
51
52 void Monitor::finishSim()
53 {
54     lock_guard< mutex > lg(l);
55     exit = 1;
56     w.notify_all();
57 }
58
59 /******************************************************************
60 class Smoker
61 {
62 private:
63     int missing_ingred;
64     Monitor *m;
65     int total;
66 public:
67     Smoker(int, Monitor *);
68     void operator()();
69 };
70
71 Smoker::Smoker(int missing, Monitor *mon) : missing_ingred(missing),
72     m(mon), total(0) {}
73
74 void Smoker::operator()()
75 {
76     while((m->canSmoke(missing_ingred)) == 0)
77     {
78         total++;
79         cout << "Smoker " << msg[missing_ingred] << " is smoking\n";
80         this_thread::sleep_for(chrono::duration<int, milli>(rand() %
81             MAXSLEEP));
82         m->finishedSmoking();
83     }
84 // cout << "Smoker " << msg[missing_ingred] << " smoked a total of "
85     << total << "\n";
86 /******************************************************************
87 class Agent
88 {
89 private:
90     int runs;
91     Monitor *m;
92 public:
93     Agent(int, Monitor *);
94     void operator()();
95
96 };
97
98 Agent::Agent(int r, Monitor *mon) : runs(r), m(mon) {}
99
100 void Agent::operator() ()
101 {
102     for(int i=0;i<runs; i++)
103     {
104         int ingreds = rand() % 3;
105         m->newIngredient(ingreds);
106     }
107     m->finishSim();
108 }
109
110 /******************************
111 int main(int argc, char *argv[])
112 {
113     Monitor m;
114     Smoker *s[3];
115     unique_ptr<thread> tp[4];
116
117     for(int i=0;i<3;i++)
118     {
119         s[i] = new Smoker(i, &m);
120         tp[i] = make_unique<thread>(ref(*s[i]));
121     }
122     Agent a(atoi(argv[1]), &m);
123     tp[3] = make_unique<thread>(ref(a));
124
125     for(int i=0;i<4;i++)
126         tp[i]->join();
127
128     return EXIT_SUCCESS;
129 }
```

The solution is made up of three classes: a Smoker class, whose instances are identified by the type of resources they require (resources are enumerated on lines 3–5), an Agent class, which runs for a predetermined number of iterations (defined in the constructor), and a Monitor class, which is used for letting the other two communicate. The key points of the solution are:

- The Monitor provides two sets of public methods:
  - A canSmoke and finishedSmoking pair employed by the Smoker threads. They correspond to a "get" and "release permit" type of methods.
  - The newIngredient and finishSim methods used by the Agent thread.
- The Agent calls the Monitor's newIngredient method by passing the type of resources that become available. The Monitor proceeds to wake up any waiting threads (line 32) and then forces the Agent thread to block until a Smoker is done (line 33).
- The Agent thread is given responsibility for program termination. After the specified number of runs is completed, the finishSim method of the monitor is called.

This in turn switches on a Boolean flag (exit) inside the monitor and wakes up all threads waiting on the condition variable w.

- Each Smoker thread runs a loop that terminates when the value returned by the Monitor's canSmoke method is non-zero. The latter method returns the value of the exit flag.

This is what a sample run of this program looks like:

```
$ ./smokers 3
Smoker having paper is smoking
Smoker having matches is smoking
Smoker having tobacco is smoking
```

### 3.9.3 General semaphores revisited

In this section we present a more powerful alternative to the C++20 counting_semaphore class template.

There are three components that are required: an integer for holding the value of the semaphore, a mutex for controlling access to the monitor, and a condition variable for blocking threads when attempting to decrement the value of a non-positive semaphore. The implementation of the basic acquire and release functionality, along with all the extra methods typically expected from modern implementations (such as releasing or acquiring multiple resources or non-blocking acquisitions), can be done as shown below:

**Listing 3.31: A general semaphore implementation using two mutex objects and an integer.**

```cpp
// File : semaphore.h and semaphore.cpp
#include <mutex>
#include <condition_variable>
class semaphore
{
private:
    int value = 0;
    std::mutex l;
    std::condition_variable block;
public:
    semaphore (int i = 0);
    semaphore (const semaphore &) = delete;
    semaphore (const semaphore &&) = delete;
    semaphore & operator= (const semaphore &) = delete;
    semaphore & operator= (const semaphore &&) = delete;
    void acquire ();
    void acquire (unsigned int i);
    void release (unsigned int i);
    int available ();
    bool try_acquire (unsigned int i = 1);
};

// semaphore::semaphore (int i)
semaphore::semaphore (int i)
{
    value = i;
}
//
void semaphore::acquire ()
{
    std::unique_lock < std::mutex > ul (l);
    value--;
    if (value < 0)
    {
        block.wait (ul);
    }
}
//
void semaphore::acquire (unsigned int i)
{
    std::unique_lock < std::mutex > ul (l);
    block.wait (ul, [&](){ return value >= i; });
    value -= i;
}
//
void semaphore::release (unsigned int i)
{
    std::lock_guard < std::mutex > guard (l);
    while (i--)
    {
        value++;
        block.notify_one ();
    }
}
//
int semaphore::available ()
{
    std::lock_guard < std::mutex > guard (l);
    return value;
}
//
bool semaphore::try_acquire (unsigned int i)
{
    std::lock_guard < std::mutex > guard (l);
    bool res = false;
    if (value >= (int) i)
    {
        value -= i;
        res = true;
    }
    return res;
}
```

In Listing 3.31 the “l” mutex defined on line 9 is used to provide atomicity to the methods of the class. The “block” condition variable is utilized for blocking a thread when the value is zero or negative (line 37). When the value of the semaphore becomes negative, its absolute value corresponds to the number of blocked threads. This property is utilized on lines 51–55 of the release() method, to wake up the “sleeping” threads.

The try_acquire() method works with any non-negative integer parameter, while acquire() comes in two flavors based on whether one or more “resources” need to be reserved. The second version (lines 41–46) acquires all resources at once, instead of trying to acquire them one at a time as in the following code:

```
void semaphore::acquire (unsigned int i)
{
    while (i--)
        this->acquire ();
}
```

The reason for not going this route is that it opens the possibility of deadlock. For example, if we have a semaphore res initialized to two and two threads trying to perform res.acquire( 2 );, we could end up with each one holding one and neither being able to proceed.

The version given in Listing 3.31 is not without problems either, as it does allow for starvation. For example, if we have one thread trying to execute res.acquire( 2 ); in competition with other threads, the possibility of getting all the resources free at one time diminishes as the number of competing threads and/or the frequency of acquire() calls increases.

## 3.10 Applying monitors in classical problems

### 3.10.1 Producers-consumers revisited

The manipulation of the buffer in the producers-consumers context is a typically lightweight affair. However, for the sake of completeness we will explore monitor-based solutions sporting both of the aforementioned designs.

### 3.10.1.1 Producers-consumers: buffer manipulation within the monitor

In this case, the monitor just needs to publish put and get methods for the producers and consumers to use. The expressive power of the monitor construct, especially in comparison to the simplicity of semaphores, becomes apparent from the solution described below:

**Listing 3.32: A monitor-based solution to the producers-consumers problem, where the buffer is encapsulated within the monitor.**

```cpp
1 // File : monitor1ProdCons.cpp
2 ...
```
