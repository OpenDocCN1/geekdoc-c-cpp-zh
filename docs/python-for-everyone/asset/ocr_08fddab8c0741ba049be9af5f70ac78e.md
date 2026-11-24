# Computing & Society 2.2 The Pentium Floating-Point Bug

![](bbox=[0.085, 0.08, 0.155, 0.15])

In 1994, Intel Corporation released what was then its most powerful processor, the Pentium. Unlike previous generations of its processors, it had a very fast floating-point unit. Intel's goal was to compete aggressively with the makers of higher-end processors for engineering workstations. The Pentium was a huge commercial success.

In the summer of 1994, Dr. Thomas Nicely of Lynchburg College in Virginia ran an extensive set of computations to analyze the sums of reciprocals of certain sequences of prime numbers. The results were not always what his theory predicted, even after he took into account the inevitable roundoff errors. Then Dr. Nicely noted that the same program did produce the correct results when running on the slower 486 processor that preceded the Pentium in Intel's lineup. This story has not happened. There has been standard behavior of floating point calculations has been standardized by the Institute for Electrical and Electronic Engineers (IEEE) and Intel claimed to adhere to the IEEE standard in both the 486 and the Pentium processors. Upon further checking, Dr. Nicely discovered that indeed there was a very small set of numbers for which the product of two numbers was computed differently on the two processors. For example,

4,195,835 - ((4,195,835/3,145,727) x 3,145,727)

is mathematically equal to 0, and it did compute as 0 on a 486 processor. On his Pentium processor the result was 256. As it turned out, Intel had independently discovered the bug in its testing and had started to produce chips that fixed the bug. The bug was caused by an error in a table that was used to speed up the floating-point multiplication algorithm of the processor. Intel determined that the problem was exceedingly rare. They claimed that under normal use, a typical consumer would only notice the problem once every 27,000 years. Unfortunately for Intel, Dr. Nicely had not been a normal user.

Now Intel had a real problem on its hands. It figured that the cost of replacing all Pentium processors that it had sold so far would cost a great deal of money. Intel already had more orders for the chip than it could produce, and it would be practically galling to have to give out the scarce chips as free replacements instead of selling them. Intel's management decided to recall and sell the Pentium processors only to replace the processors only for those customers who could prove that their work required absolute precision in mathematical calculations. Naturally, that did not go over well with the hundreds of thousands of customers who had paid retail prices with $700 and more for a Pentium chip and did not want to live with the nagging feeling that perhaps, one day, their income tax program would produce a faulty return.

Ultimately, Intel caved in to public demand and replaced all defective chips, at a cost of about 475 million dollars.

![](bbox=[0.525, 0.39, 0.925, 0.59])

This graph shows a set of numbers for which the original Pentium processor obtained the wrong quotient.

# 2.6 Graphics: Simple Drawings

There are times when you may want to include simple drawings such as figures, graphs, or charts in your programs. Although the Python library provides a module for creating full graphical applications, it is beyond the scope of this book.

To help you create simple drawings, we have included a graphics module with the book that is a simplified version of Python's more complex library module. The module code and usage instructions are available with the source code for the book on our companion web site. In the following sections, you will learn all about this module, and how to use it for creating simple drawings that consist of basic geometric shapes and text.

![](bbox=[0.755, 0.73, 0.925, 0.88])

You can make simple drawings out of lines, rectangles, and circles.