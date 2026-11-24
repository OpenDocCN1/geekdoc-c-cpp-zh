
Reason: confusion about precedence has been repeatedly found in code written by programmers with a weak C/C++ background.

We left gaps in the numbering so that we could add new rules without changing the numbering of existing ones and still have the general classification recognized through the numbering. It is very common for rules to become known by their number, so that renumbering would be resisted by the users.

### 25.6.3 Real coding standards

There are lots of C++ coding standards. Most are corporate and not widely available. In many cases, that's probably a good thing except possibly for the programmers of those corporations. Here is a list of standards that – when used appropriately in areas to which they apply – can do some good:

Henricsson, Mats, and Erik Nyquist. Industrial Strength C++: Rules and Recommendations. Prentice Hall, 1996. ISBN 0131209655. A set of rules written in a telecommunications company. Unfortunately, these rules are somewhat dated: the book was published before the ISO C++ standard. In particular, templates don't enter the picture to the extent they would have had these rules been written today.

Lockheed Martin Corporation. "Joint Strike Fighter Air Vehicle Coding Standards for the System Development and Demonstration Program." Document Number 2RDU00001 Rev C. December 2005. Colloquially known as "JSF++": a set of rules written at Lockheed Martin Aero for air vehicle (read "airplane") software. These rules really were written by and for programmers who produce software upon which human lives depend. www.research.att.com/~bs/JSF-AV.rules.pdf.

Programming Research. High-integrity C++ Coding Standard Manual Version 2.4. www.programmingresearch.com.

Sutter, Herb, and Andrei Alexandrescu. C++ Coding Standards: 101 Rules, Guidelines, and Best Practices. Addison-Wesley, 2004. ISBN 0321113586. This is more of a "meta coding standard", that is, instead of specific rules it is guidance on which rules are good and why.

Note that there is no substitute for knowing your application area, your programming language, and the relevant programming technique. For most applications – and certainly for most embedded systems programming – you also need to know your operating system and/or hardware architecture. If you need to use C++ for low-level coding, have a look at the ISO C++ committee's report on performance (ISO/IEC TR 18015, www.research.att.com/~bs/performanceTR.pdf); by "performance" they/we primarily mean "embedded systems programming."

Language dialects and proprietary languages abound in the embedded systems world, but whenever you can, use standardized language (such as ISO C++), tools, and libraries. That will minimize your learning curve and increase the likelihood that your work will last.

## Drill

- 1. Run this:
  
    ```cpp
    int v = 1; for (int i = 0; i < sizeof(v)*8; ++i) { cout << v << '1'; v<<=1; }
    ```
- 2. Run that again with v declared to be an unsigned int.
- 3. Using hexadecimal literals, define short unsigned ints:
  - a. With every bit set
  - b. The lowest (least significant) bit set
  - c. The highest (most significant) bit set
  - d. The lowest byte all set
  - e. The highest byte all set
  - f. Every second bit set (and the lowest bit 1)
  - g. Every second bit set (and the lowest bit 0)
- 4. Print each as a decimal and as a hexadecimal.
- 5. Do 3 and 4 using bit manipulation operations (|, &, <<, >>) and (only) the literals 1 and 0.

## Review

- 1. What is an embedded system? Give ten examples, out of which at least three should not be among those mentioned in this chapter.
- 2. What is special about embedded systems? Give five concerns that are common.
- 3. Define predictability in the context of embedded systems.
- 4. Why can it be hard to maintain and repair an embedded system?
- 5. Why can it be a poor idea to optimize a system for performance?
- 6. Why do we prefer higher levels of abstraction to low-level code?
- 7. What are transient errors? Why do we particularly fear them?
- 8. How can we design a system to survive failure?
- 9. Why can't we prevent every failure?
- 10. What is domain knowledge? Give examples of application domains.
- 11. Why do we need domain knowledge to program embedded systems?
- 12. What is a subsystem? Give examples.
- 13. From a C++ language point of view, what are the three kinds of storage?
- 14. When would you like to use free store?
- 15. Why is it often infeasible to use free store in an embedded system?
- 16. When can you safely use new in an embedded system?
- 17. What is the potential problem with std::vector in the context of embedded systems?
- 18. What is the potential problem with exceptions in the context of embedded systems?
- 19. What is a recursive function call? Why do some embedded systems programmers avoid them? What do they use instead?
- 20. What is memory fragmentation?
- 21. What is a garbage collector (in the context of programming)?
- 22. What is a memory leak? Why can it be a problem?
- 23. What is a resource? Give examples.
- 24. What is a resource leak and how can we systematically prevent it?
- 25. Why can't we easily move objects from one place in memory to another?
- 26. What is a stack?
- 27. What is a pool?
- 28. Why doesn't the use of stacks and pools lead to memory fragmentation?
- 29. Why is reinterpret_cast necessary? Why is it nasty?
- 30. Why are pointers dangerous as function arguments? Give examples.
- 31. What problems can arise from using pointers and arrays? Give examples.
- 32. What are alternatives to using pointers (to arrays) in interfaces?
- 33. What is "the first law of computer science"?
- 34. What is a bit?
- 35. What is a byte?
- 36. What is the usual number of bits in a byte?
- 37. What operations do we have on sets of bits?
- 38. What is an "exclusive or" and why is it useful?
- 39. How can we represent a set (sequence, whatever) of bits?
- 40. How do we conventionally number bits in a word?
- 41. How do we conventionally number bytes in a word?
- 42. What is a word?
- 43. What is the usual number of bits in a word?
- 44. What is the decimal value of 0x77?
- 45. What sequence of bits is 0xab?
- 46. What is a bitset and when would you need one?
- 47. How does an unsigned int differ from a signed int?
- 48. When would you prefer an unsigned int to a signed int?
- 49. How would you write a loop if the number of elements to be looped over was very high?
- 50. What is the value of an unsigned int after you assign -3 to it?
- 51. Why would we want to manipulate bits and bytes (rather than higher-level types)?
- 52. What is a bitfield?
- 53. For what are bitfields used?
- 54. What is encryption (enciphering)? Why do we use it?
- 55. Can you encrypt a photo?
- 56. What does TEA stand for?
- 57. How do you write a number to output in hexadecimal notation?
- 58. What is the purpose of coding standards? List reasons for having them.
- 59. Why can't we have a universal coding standard?
- 60. List some properties of a good coding standard.
- 61. How can a coding standard do harm?
- 62. Make a list of at least ten coding rules that you like (have found useful)?
  Why are they useful?
- 63. Why do we avoid ALL_CAPITAL identifiers?

## Terms

- address encryption pool
- bit exclusive or predictability
- bitfield gadget real time
- bitset garbage collector resource
- coding standard hard real time soft real time
- embedded system leak unsigned

## Exercises

- 1. If you haven't already, do the Try this exercises in this chapter.
- 2. Make a list of words that can be spelled with hexadecimal notation. Read 0 as o, read 1 as l, read 2 as z, etc. For example, Foo1 and Beef. Kindly minimize vulgarities from the list before submitting it for grading.
- 3. Initialize a 32-bit signed integer with the bit patterns and print the result: all zeros, all ones, alternating ones and zeros (starting with a leftmost one), alternating zeros and ones (starting with a leftmost zero), the 110011001100 ... pattern, the 001100110011 ... pattern, the pattern of all-one bytes and all-zero bytes starting with an all-ones byte, the pattern of all-one bytes and all-zero bytes starting with an all-zeros byte. Repeat that exercise with a 32-bit unsigned integer.
- 4. Add the bitwise logical operators &, |, ^, and ~ to the calculator from Chapter 7.
- 5. Write an infinite loop. Execute it.
- 6. Write an infinite loop that is hard to recognize as an infinite loop. A loop that isn't really infinite because it terminates after completely consuming some resource is acceptable.
- 7. Write out the hexadecimal values from 0 to 400; write out the hexadecimal values from -200 to 200.
- 8. Write out the numerical values of each character on your keyboard.
