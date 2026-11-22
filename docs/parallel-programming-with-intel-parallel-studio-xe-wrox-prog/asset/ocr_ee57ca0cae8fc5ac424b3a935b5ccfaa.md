Listing 8-1 gives an example of using Cilk Plus holders and how you can create your own wrapper.

# LISTING 8-1: Using Cilk Plus holders

Available for download on Wrox.com

```
1: #include <cilk/holder.h>
2: 
3: cilk::holder<int> g;
4: 
5: // code that uses Cilk Plus holder
6: void test1()
7: {
8:     int i;
9:     g() = 8;
10:    cilk_spawn[]
11:    {
12:        g()=100;
13:        i = g();
14:    }
15:    g() = 37;
16:    cilk_sync;
17: }
18: 
19: // template for wrapper
20: template <typename T>
21: class myholder
22: {
23:     private:
24:        cilk::holder<T> m_holder;
25:     public:
26:        myholder<T>& operators=(const T &rhs)
27:        {
28:            m_holder() = rhs;return *this;
29:        }
30:        operator T &(return m_holder();)
31:     };
32: 
33: // code that uses the wrapper
34: myholder<int> h;
35: void test2()
36: {
37:     int i;
38:     h = 8;
39:     cilk_spawn[]
40:     {
41:        h=100;
42:        i = h;
43:     }
44:     h = 37;
45:     cilk_sync;
46: }
```