+   8. Add a text-based interface to the graphics interface library from Chapters 12–15. For example, the string `Circle(Point(0,1),15)` should generate a call `Circle(Point(0,1),15)`. Use this text interface to make a “kid’s drawing” of a two-dimensional house with a roof, two windows, and a door.

+   9. Add a text-based output format for the graphics interface library. For example, when a call `Circle(Point(0,1),15)` is executed, a string like `Circle(Point(0,1),15)` should be produced on an output stream.

+   10. Use the text-based interface from exercise 9 to write a better test for the graphical interface library.

+   11. Time the sum example from §26.6 with m being square matrices with dimensions 100, 10,000, 1,000,000, and 10,000,000. Use random element values in the range [-10:10). Rewrite the calculation of v to use a more efficient (not O(N^2)) algorithm and compare the timings.

+   12. Write a program that generates random floating-point numbers and sort them using std::sort(). Measure the time used to sort 500,000 doubles and 5,000,000 doubles.

+   13. Repeat the experiment in the previous exercise, but with random strings of lengths in the [0:100) range.

+   14. Repeat the previous exercise, except using a map rather than a vector so that we don’t need to sort.

# Postscript

As programmers, we dream about writing beautiful programs that just work – preferably the first time we try them. The reality is different: it is hard to get programs right, and it is hard to get them to stay right as we (and our colleagues) work to improve them. Testing – including design for testing – is a major way of ensuring that the systems we ship actually work. Whenever we reach the end of a day in our highly technological world, we really ought to give a kind thought to the (often forgotten) testers.