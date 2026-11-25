
## 26.3.3.2 Resource management

Consider this nonsense function:

```cpp
void do_resources1(int a, int b, const char* s) // messy function
    // undisciplined resource use
{
    FILE* f = fopen(s, "r");        // open file (C style)
    int* p = new int[a];            // allocate some memory
    if (b<0) throw Bad_arg();       // maybe throw an exception
    int* q = new int[b];            // allocate some more memory
    delete[] p;                     // deallocate the memory pointed to by p
}
```

To test do_resources1(), we have to consider whether every resource acquired has been properly disposed of, that is, whether every resource has been either released or passed to some other function.

Here, it is obvious that

- The file named s is not closed
- The memory allocated for p is leaked if b<=0 or if the second new throws
- The memory for q is leaked if 0<b

In addition, we should always consider the possibility that an attempt at opening a file might fail. To get this miserable result, we deliberately used a very old-fashioned programming style (fopen is the standard C way of opening files). We could have made the job for testers more straightforward by writing

```cpp
void do_resources2(int a, int b, const char* s) // less messy function
{
    ifstream is(s);                 // open file
    vector<int> v1(a);              // create vector (owning memory)
    if (b<0) throw Bad_arg();       // maybe throw an exception
    vector<int> v2(b);              // create another vector (owning memory)
}
```

Now every resource is owned by an object with a destructor that will release it. Considering how we could write a function more simply (more cleanly) is sometimes a good way to get ideas for testing. The "Resource Acquisition Is Initialization" (RAII) technique from §19.5.2 provides a general strategy for this kind of resource management problem.

Please note that resource management is not just checking that every piece of memory allocated is deleted. Sometimes we receive resources from elsewhere (e.g., as an argument), and sometimes we pass resources out of a function (e.g., as a return value). It can be quite hard to determine what is right about such cases. Consider:

```cpp
FILE* do_resources3(int a, int* p, const char* s)     // messy function
// undisciplined resource passing
{
    FILE* f = fopen(s, "r");
    delete p;
    delete var;
    var = new int[27];
    return f;
}
```

Is it right for do_resources3() to pass the (supposedly) opened file back as the return value? Is it right for do_resources3() to delete the memory passed to it as the argument p? We also added a really sneaky use of the global variable var (obviously a pointer). Basically, passing resources in and out of functions is common and useful, but to know if it is correct requires knowledge of a resource management strategy. Who owns the resource? Who is supposed to delete/release it? The documentation should clearly and simply answer those questions. (Dream on.) In either case, passing of resources is a fertile area for bugs and a tempting target for testing.

Note how we (deliberately) complicated the resource management example by using a global variable. Things can get really messy when we start to mix the sources of likely bugs. As programmers, we try to avoid that. As testers, we look for such examples as easy pickings.

## 26.3.3.3 Loops

We have looked at loops when we discussed binary_search(). Basically most errors occur at the ends:

- Is everything properly initialized when we start the loop?
- Do we correctly end with the last case (often the last element)?

Here is an example where we get it wrong:

```cpp
int do_loop(const vector<int>& v)     // messy function
// undisciplined loop
{
    int i;
    int sum;
    while(i<=v.size()) sum+=v[i];
    return sum;
}
```

There are three obvious errors. (What are they?) In addition, a good tester will immediately spot the opportunity for an overflow where we are adding to sum:

- Many loops involve data and might cause some sort of overflow when they are given large inputs.

A famous and particularly nasty loop error, the buffer overflow, falls into the category that can be caught by systematically asking the two key questions about loops:

```cpp
char buf[MAX];        // fixed-size buffer

char* read_line()     // dangerously sloppy
{
    int i = 0;
    char ch;
    while(cin.get(ch) && ch != '\n') buf[i++] = ch;
    buf[i+1] = 0;
    return buf;
}
```

Of course, _you_ wouldn't write something like that! (Why not? What's so wrong with read_line()?) However, it is sadly common and comes in many variations, such as

```cpp
// dangerously sloppy:
gets(buf);            // I read a line into buf
scanf("%s", buf);     // I read a line into buf
```

Look up gets() and scanf() in your documentation and avoid them like the plague. By “dangerous,” we mean that such buffer overflows are a staple of “cracking” — that is, break-ins — on computers. Many implementations now warn against gets() and its cousins for exactly this reason.

## 26.3.3.4 Branching

Obviously, when we have to make a choice, we may make the wrong choice. This makes if-statements and switch-statements good targets for testers. There are two major problems to look for:

- Are all possibilities covered?
- Are the right actions associated with the right possibilities?

### Consider this nonsense function:

```cpp
void do_branch(int x, int y)   // messy function
{   // ill disciplined use of if
    if (x<0) {
        if (y<0)
            cout << "very negative\n";
        else
            cout << "somewhat negative\n";
    } else if (x>0) {
        if (y>0)
            cout << "very positive\n";
        else
            cout << "somewhat positive\n";
    }
}
```

The most obvious error here is that we “forgot” the case where x is 0. When testing against zero (or for positive and negative values), zero is often forgotten or lumped with the wrong case (e.g., considered negative). Also, there is a more subtle (but not uncommon) error lurking here: the actions for (x>0 && y<0) and (x<0 && y>0) have “somehow” been reversed. This happens a lot with cut-and-paste editing.

The more complicated the use of if-statements is, the more likely such errors become. From a tester’s point of view, we look at such code and try to make sure that every branch is tested. For do_branch() the obvious test set is

```cpp
do_branch(-1,-1);
do_branch(-1, 1);
do_branch(1,-1);
do_branch(1,1);
do_branch(-1,0);
do_branch(1,0);
do_branch(0,-1);
do_branch(0,1);
do_branch(0,0);
```

Basically, that’s the brute-force “try all the alternatives” approach after we noticed that do_branch() tested against 0 using < and >. To catch the wrong actions for positive values of x, we have to combine the calls with their desired output.

Dealing with switch-statements is fundamentally similar to dealing with if-statements.

```cpp
void do_branch(int x, int y) // messy function
   // ill disciplined use of switch
{
   if (y<0 && y<=3)
      switch (x) {
         case 1:
            cout << "one\n";
            break;
         case 2:
            cout << "two\n";
         case 3:
            cout << "three\n";
      }
}
```

Here we have made four classic mistakes:

- We range checked the wrong variable (y instead of x).
- We forgot a break statement leading to a wrong action for x==2.
- We forgot a default case (thinking we had taken care of that with the if-statement).
- We wrote y<0 when we meant to say 0<y.

As testers, we always look for unhandled cases. Please note that “just fixing the problem” is not enough. It may reappear when we are not looking. As testers, we want to write tests that systematically catch errors. If we just fixed this simple code, we may very well get our fix wrong so that it either doesn’t solve the problem or introduces new and different errors. The purpose of looking at the code is not really to spot errors (though that’s always useful), but to design a suitable set of tests that will catch all errors (or, more realistically, will catch many errors).

Note that loops have an implicit “if”: they test whether we have reached the end. Thus loops are also branching statements. When we look at programs containing branching, the first question is always, “Have we covered (tested) every branch?” Surprisingly that is not always possible in real code (because in real code, a function is called as needed by other functions and not necessarily in all possible ways). Consequently, a common question for testers is, “What is your code coverage?” and the answer had better be, “We tested most branches,” followed by an explanation of why the remaining branches are hard to reach. 100% coverage is the ideal.
