
if (r != t.res) {
    cout << "failure: test " << t.label
         << " binary_search: "
         << "t.seq.size() == " << " elements, val==" << t.val
         << " -> " << t.res << "\n";
    ++error_count;
}
}
return error_count;
}

int main()
{
int errors = test_all();
cout << "number of errors: " << errors << "\n";
}

- {1.1 {1,2,3,5,8,13,21} 1 }
- {1.2.5 {1,2,3,5,8,13,21} 1 }
- {1.38 {1,2,3,5,8,13,21} 1 }
- {1.421 {1,2,3,5,8,13,21} 1 }
- {1.5-7 {1,2,3,5,8,13,21} 0 }
- {1.64 {1,2,3,5,8,13,21} 0 }
- {1.722 {1,2,3,5,8,13,21} 0 }

- {21 { } 0 }
- {3.11 {1} 1 }
- {3.20 {1} 0 }
- {3.32 {1} 0 }

Here we see why we used a string label rather than a number: that way we can “number” our tests using a more flexible system – here using a decimal system to indicate separate tests for the same sequence. A more sophisticated format would eliminate the need to repeat a sequence in our test data file.

## 26.3.2.3 Random sequences

When we choose values to be used in testing, we try to outwit the implementers (who are often ourselves) and to use values that focus on areas where we know bugs can hide (e.g., complicated sequences of conditions, the ends of sequences, loops, etc.). However, that's also what we did when we tried to write and debug the code. So, we might repeat a logical mistake from the design when we design the tests and completely miss a problem. This is one reason it is a good idea to have someone different from the developer(s) involved with designing the tests. We have one technique that occasionally helps with that problem: just generate (a lot of) random values. For example, here is a function that writes a test description to cout using rand_int() from §24.7:

```cpp
void make_test(const string& lab, int n, int base, int spread)
// write a test description with the label lab to cout
// generate a sequence of n elements starting at base
// the average distance between elements is spread
{
    cout << "<" << lab << ">" << n << "\n";
    vector<int> v;
    int elem = base;
    for (int i = 0; i<n; ++i) { // make elements
        elem += rand_int(spread);
        v.push_back(elem);
    }

    int val = base + rand_int(elem-base); // make search value
    bool found = false;
    for (int i = 0; i<n; ++i) { // print elements and see if val is found
        if (v[i]==val) found = true;
        cout << v[i] << " ";
    }
    cout << "> " << found << " ]\n";
}
```

Note that we did not use binary_search to see if the random val was in the random sequence. We can't use what we are testing to determine the correct value of a test. Actually, binary_search isn't a particularly suitable example of the brute-force random number approach to testing. We doubt that this will find any bugs that are not picked up by our "hand-crafted" tests, but often this technique is useful. Anyway, let's make a few random tests:

```cpp
int no_of_tests = rand_int(100); // make about 50 tests
for (int i = 0; i<no_of_tests; ++i) {
    string lab = "rand_test_";
    make_test(lab+to_string(i), // to_string from §23.2
        rand_int(500),    // number of elements
        0,                // base
        rand_int(50));    // spread
}
```

Generated tests based on random numbers are particularly useful when we need to test the cumulative effects of many operations where the result of an operation depends on how earlier operations were handled, that is, when a system has state; see §5.2.

The reason that random numbers are not all that useful for binary_search is that each search of a sequence is independent of all other searches of that sequence. That of course assumes that the implementation of binary_search hasn't done something terminally stupid, such as modifying its sequence. We have a better test for that (exercise 5).

## 26.3.3 Algorithms and non-algorithms

We have used binary_search() as an example. It's a proper algorithm with

- Well-specified requirements on its inputs
- A well-specified effect on its outputs (in this case, no effects)
- No dependencies on objects that are not its explicit inputs
- Without serious constraints imposed by the environment (e.g., no specified time, space, or resource-sharing requirements)

It has obvious and explicitly stated pre- and post-conditions (§5.10). In other words, it's a tester's dream. Often, we are not so lucky: we have to test messy code that (at best) is defined by a somewhat sloppy English text and a couple of diagrams.

Wait a minute! Are we indulging in sloppy logic here? How can we talk about correctness and testing when we don't have a precise specification of what the code is supposed to do? The problem is that much of what needs to be done in software is not easy to specify in perfectly clear mathematical terms. Also, in many cases where it in theory could be specified like that, the math is beyond the abilities of the programmers who write and test the code. So we are left with the ideal of perfectly precise specifications and a reality of what someone (such as us) can manage under real-world conditions and time pressures.

So, assume that you have a messy function that you have to test. By “messy” we mean:

- Inputs: Its requirements on its (explicit or implicit) inputs are not specified quite as well as we would like.
- Outputs: Its (explicit or implicit) outputs are not specified quite as well as we would like.
- Resources: Its use of resources (time, memory, files, etc.) are not specified quite as well as we would like.

By "explicit or implicit" we mean that we have to look not just at the formal parameter and the return value, but also on any effects on global variables, iostreams, files, free-store memory allocation, etc. So, what can we do? First of all, such a function is almost certainly too long – or we could have stated its requirements and effects more clearly. Maybe we are talking about a function that is five pages long or uses "helper functions" in complicated and non-obvious ways. You may think that five pages are a lot for a function. It is, but we have seen much, much longer functions than that. Unfortunately, they are not uncommon.

If it is our code and if we had time, we would first of all try to break such a "messy function" up into smaller functions that each come closer to our ideals of a well-specified function and first test those. However, here we will assume that our aim is to test the software – that is, to systematically find as many errors as possible – rather than (just) fixing bugs as we find them.

So, what do we look for? Our job as testers is to find errors. Where are bugs likely to hide? What characterizes code that is likely to contain bugs?

- Subtle dependencies on "other code": look for use of global variables, non-const reference arguments, pointers, etc.
- Resource management: look for memory management (new and delete), file use, locks, etc.
- Look for loops: check end conditions (as for binary_search()).
- if-statements and switches (often referred to as "branching"): look for errors in their logic.

Let's look at examples of each.

### 26.3.3.1 Dependencies

Consider this nonsense function:

```cpp
int do_dependent(int a, int& b) // messy function
// undisciplined dependencies
{
    int val ;
    cin>>val;
    vec[val] += 10;
    cout << a;
    b++;
    return b;
}
```

To test do_dependent(), we can't just synthesize sets of arguments and see what it does with them. We have to take into account that it uses the global variables cin, cout, and vec. That's pretty obvious in this little nonsense function, but in real code this may be hidden in a larger amount of code. Fortunately, there is software that can help us find such dependencies. Unfortunately, it is not always easily available or widely used. Assuming that we don't have analysis software to help us, we go through the function line by line, listing all its dependencies.

To test do_dependent(), we have to consider

- Its inputs:
  - The value of a
  - The value of b and the value of the int referenced by b
  - The input from cin (into val) and the state of cin
  - The state of cout
  - The value of vec, in particular, the value of vec[val]
- Its outputs:
  - The return value
  - The value of the int referenced by b (we incremented it)
  - The state of cin (beware of stream state and format state)
  - The state of cout (beware of stream state and format state)
  - The state of vec (we assigned to vec[val])
  - Any exceptions that vec might have thrown (vec[val] might be out of range)

This is a long list. In fact, that list is longer than the function itself. This goes a long way toward explaining our dislike of global variables and our concerns about non-const references (and pointers). There really is something very nice about a function that just reads its arguments and produces a result as a return value: we can easily understand and test it.

Once the inputs and outputs are identified, we are basically back to the binary_search() case. We simply generate tests with input values (for explicit and implicit inputs) to see if they give the desired outputs (considering both implicit and explicit outputs). With do_dependent(), we would probably start with a very large val and a negative val, to see what happens. It looks as if vec had better be a range-checked vector (or we can very simply generate really bad errors). We would of course check what the documentation said about all those inputs and outputs, but with a messy function like that we have little hope of the specification being complete and precise, so we will just break the functions (i.e., find errors) and start asking questions about what is correct. Often, such testing and questions should lead to a redesign.
