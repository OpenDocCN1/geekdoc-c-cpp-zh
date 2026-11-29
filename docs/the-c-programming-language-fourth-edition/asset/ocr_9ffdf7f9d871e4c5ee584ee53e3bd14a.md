Launching asynchronous computation and returning results, **future**, **promise**, and **async():**

§5.3.5, §42.4.6; Detlef Vollmann, Lawrence Crowl, Bjarne Stroustrup, and Herb Sutter.

+   •

The garbage collection interface: §34.5; Michael Spertus and Hans Boehm.

+   •

A regular expression library, **regexp**: §5.5, Chapter 37; John Maddock.

+   •

A random number library: §5.6.3, §40.7; Jens Maurer and Walter Brown. It was about time.

I shipped the first random number library with “C with Classes” in 1980.

Several utility components were tried out in Boost:

+   •

A pointer for simply and efficiently passing resources, **unique_ptr**: §5.2.1, §34.3.1; Howard E. Hinnant. This was originally called **move_ptr** and is what **auto_ptr** should have been had we known how to do so for C++98.

+   •

A pointer for representing shared ownership, **shared_ptr**: §5.2.1, §34.3.2; Peter Dimov. A successor to the C++98 **counted_ptr** proposal from Greg Colvin.

# Notes to the Reader