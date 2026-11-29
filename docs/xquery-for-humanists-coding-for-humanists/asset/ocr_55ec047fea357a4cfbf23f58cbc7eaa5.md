| Iteration | Letters | First Letter | Last Letter | Result |
|---|---|---|---|---|
| 1 | racecar | 114 (r) | 114 (r) | true () (recursive case) |
| 2 | aceca | 97 (a) | 97 (a) | true () (recursive case) |
| 3 | cec | 99 (c) | 99 (c) | true () (recursive case) |
| 4 | e | 101 (e) | 101 (e) | true () (base case) |

A function that calls itself repeatedly until some base case is satisfied constitutes a recursive function. The logic of a recursive function might be hard to follow at first. Just keep in mind that this function will keep calling itself with more or more abbreviated strings until it either receives the empty sequence or finds an inequality between letters at the extremities.

Solving a problem with recursion will win you bonus points with professional programmers. But, apart from impressing colleagues, what are the practical uses of recursion? In the next subsection, we show how to solve complex transformations in XQuery using recursion and an expression called typeswitch.

# 8.4.1 Transforming Data with Recursive Typeswitch

Recursive typeswitch is an indispensable technique for transforming your data—which for most digital humanities applications is stored in media-neutral formats like TEI—into another format, such as HTML, for publication on the web. In this respect, it functions as a replacement for XSLT stylesheets. But the technique is broadly applicable and can be used not just for converting formats but also for enriching data, trimming data, or creating tables of contents. It’s a scalpel and a trowel, all in one. Before getting to the technique itself, let’s imagine a scenario in which you have a paragraph of TEI and want to turn it into HTML for publishing online:

```
<div xmlns="http://www.tei-c.org/ns/1.0">
<p>Lincoln is dead! The body of the victim of a
mad assassin has disappeared from the surface of the
earth, but his spirit is immortal. This spirit soars
above the tomb where rest the mortal remains of one
who was—</p>
```