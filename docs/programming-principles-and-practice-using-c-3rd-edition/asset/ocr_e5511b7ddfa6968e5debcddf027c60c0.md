```
default_random_engine engine2(7777); // use 7777 instead of the default starting value
// ...
engine2.seed(9876); // start a new sequence from 9876
```

To make a sequence unpredictable, seed it with something unpredictable, such as the time of creation. In PPP.support, we provide a function seed() to seed the engine used by random_int():

```
void seed(int s); // seed with s
void seed(); // seed with a really unpredictable value
```

The random_int() and seed() functions expose just a tiny fraction of the sophisticated random component of the standard library, but it is simple and is sufficient for a wide range of uses.

# Drill

Below are 25 code fragments. Each is meant to be inserted into this “scaffolding”:

```
#include "PPP.h"
int main()
try {
<your code here>
return 0;
}
catch (exception& e) {
cerr << "error: " << e.what() << '\n';
return 1;
}
catch (...) {
cerr << "Oops: unknown exception!\n";
return 2;
}
```

Each has zero or more errors. Your task is to find and remove all errors in each program. When you have removed those bugs, the resulting program will compile, run, and write “Success!” Even if you think you have spotted an error, you still need to enter (the original, unimproved) program fragment and test it; you may have guessed wrong about what the error is, or there may be more errors in a fragment than you spotted. Also, one purpose of this drill is to give you a feel for how your compiler reacts to different kinds of errors. Do not enter the scaffolding 25 times – that’s a job for cut and paste or some similar “mechanical” technique. Do not fix problems by simply deleting a statement; repair them by changing, adding, or deleting a few characters.

+   [1] cout << "Success!\n";
+   [2] cout << "Success!\n";
+   [3] cout << "Success!" << '!n';
+   [4] cout << success << '\n';
+   [5] string res = 7; vector<int> v(10); v[5] = res; cout << "Success!\n";
+   [6] vector<int> v(10); v[5] = 7; if (v[5]!=7) cout << "Success!\n";