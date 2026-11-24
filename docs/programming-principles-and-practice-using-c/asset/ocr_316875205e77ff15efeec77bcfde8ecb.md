```
string name;
cout << "Please enter your first name\n";
cin >> name;
cout << "Hello, " << name << '\n';
}
```

We promise never to do that for any namespace except std.

# Drill

+   1. Create three files: my.h, my.cpp, and use.cpp. The header file my.h contains

```
extern int foo();
void print_foo();
void print(int);
```

The source code file my.cpp #includes my.h and std_lib_facilities.h, defines print_foo() to print the value of foo using cout, and print(int) to print the value of i using cout.

The source code file use.cpp #includes my.h, defines main() to set the value of foo to 7 and print it using print_foo(), and to print the value of 99 using print(). Note that use.cpp does not #include std_lib_facilities.h as it doesn't directly use any of those facilities.

Get these files compiled and run. On Windows, you need to have both use.cpp and my.cpp in a project and use { char cc; cin>>cc; } in use.cpp to be able to see your output.

+   2. Write three functions swap_v(int,int), swap_r(int&,int&), and swap_cr(const int&, const int&). Each should have the body

```
{ int temp; temp = a, a=b; b=temp; }
```

where a and b are the names of the arguments.

Try calling each swap like this

```
int x = 7;
int y = 9;
swap(x,y); // replace ? by v, r, or cr
swap(7,9);
const int cx = 7;
const int cy = 9;
swap(cx,cy);
swap(7.7,9.9);
```